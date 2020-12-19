A "calling convention" is the protocol used by a computer so it knows what is going on when a 
function/subroutine is called.

Although VCC's computers have no calling convention built-in, this is the recommended one. It's also the convention
used by all programs you may find out in the world.

The **caller** puts the first argument into R0, and pushes the remaining arguments onto the stack from right to left.
It then calls `CALL`.

The **callee** then does whatever it needs to do with R0, along with any extra arguments the caller may have pushed 
using stackvalue notation. The return value is moved into R0, and `RET` is called to return to the caller.

So, this code in some C-like language:

```
i16 my_function(i16 a, i16 b, i16 c) {
    return a + b + c;
}

my_function(1, 2, 3);
```

would probably be written like this in VCC-Assembly:

```
; Assume all registers are 16 bits long here, including SP and IP.
JUMP $MAIN

$MY_FUNCTION:
    ; a is in R0
    ; Currently our stack looks like this:
    ; ... XX [XX XX] [XX XX] [XX XX] XX XX ...
    ;        |       |       |   ^^SP
    ;        C       B       |
    ;                        Return address
    ADD R0 @2'-3 ; Adding B
    ADD R0 @2'-5 ; Adding C
    ; Our result is already in R0, so we can just return!
    RET
    ; The return address is popped off the stack and
    ; we return to it.

$MAIN:
    MOV 1 R0    ; A
    PUSH 0x0002 ; B 
    ; (remember to pad the literal with 0s to make it 2 bytes long)
    PUSH 0x0003 ; C
    CALL $MY_FUNCTION
    ; With any luck, R0 is now 5.
```