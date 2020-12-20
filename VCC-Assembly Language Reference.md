## Nomenclature

An *instruction* is one action a computer does. One instruction is executed per CPU per tick, every tick the CPU is
not waiting on something.

Instructions consist of an *opcode* and 0 or more *arguments*. An opcode tells the computer what to do, and the
arguments tell the computer what data to operate on, more or less.

For example, `ADD R4 R2` is an instruction. `ADD` is the opcode; it tells the computer "add argument 1 and argument 2,
and store the result in argument 1". `R4` and `R2` are the arguments; they mean Registers #4 and #2. 
Altogether, this tells the computer "add R4 and R2, and store the result in R4".

Well, the computer does not actually execute `ADD R4 R2`. It only knows about bytes. When a villager compiles a program
for you, `ADD R4 R2` turns into bytes that the computer understands. For the most part, you don't need to worry about
that, but there will be a reference document for that. Soon. Ish.

## Arguments

Here are the types of arguments.

### Literal

Just a plain ol' number slapped right in the middle of your code.

Literals can only be up to 64 bits long. If you *really* need more for some awful reason, write it into ROM.

Trying to read more bytes than the size of a literal returns 0 as the most significant bits. Trying to read
too few returns only the least significant bits.

Example: 

```
; In this example, R1 is 4 bytes long.

$VALUE = 0x1234

; Write 1 byte to R1 (too few)
MOV 1 R0
WRITE R0 $VALUE R1
; R1 = 0x00000034

; Write 4 bytes to R1 (too many)
MOV 4 R0
WRITE R0 $VALUE R1
; R1 = 0x00001234
```

When writing a literal in decimal, it will use the fewest number of bytes it can and still fit the whole literal.
When writing in hex, you can control how long you want the literal to be by putting extra 0s in front.

`0x01` is 1 byte, `0x0001` is 2 bytes, and `0x0000000001` is 5 bytes.

### Register

One of your computer's registers. In assembly, they are written `R0`, `R1`, `R2`... etc. These are called "indexed
registers", because you refer to them by their index.

There are also some special 1-byte registers that come with your CPU:

Writing any values to the `NIL` register does nothing, and reading from here produces 0.

Each bit of the `FLAGS` register means a different thing, that tells you about the results
of various opcodes. Counting from the right:
* Bits 0 and 1 are the Underflow and Overflow flags. They are set on math operations: 1 if the operation 
over/underflowed, and 0 otherwise. Together these are known as the "math flags."
* Bits 2 and 3 are the Expand and Squish flags. They are set on move operations. Expand is set to 1 if
the destination was larger than the source (so the upper bits had to be padded), and 0 otherwise.
Squish is set to 1 if the destination was smaller than the source (so the upper bits were discarded),
and 0 otherwise. Together these are known as the "move flags."
* Other bits are unused.

You can write to the flags register, but it is HEAVILY discouraged.

Finally, there are two special variable-length registers.

* `IP`, or the instruction pointer, holds the memory address of the opcode about to be executed, unsigned.
* `SP`, or the stack pointer, can be used to load values in memory near it immediately.

Both of these registers start at 1 byte. They can be extended by putting Register Blocks above and below the CPU
(the sides are marked with an `I` for IP and `S` for SP). Each Register Block makes the corresponding
register one byte longer.

#### More about the Stack Pointer

The Stack is the first part of your RAM. Although there is technically nothing special about this region,
the CPU uses it with the Stack Pointer.

SP is a signed value that points to the top of the stack. At 0, it points to the first byte of RAM. Increasing it points 
it  further into RAM; decreasing it may point it into ROM or XRAM (but you shouldn't do that unless you know 
what you are doing).

Bytes within -128 to 127 places of the SP can be loaded immediately (aka, they are IVs).  These are known as 
"stackvalues".

In assembly, a stackvalue is written with an `@`, a literal, and a `'` to end it before another IV. It means 
"a number of bytes at the stack pointer, offset by the IV". So, `@2'4` means "the two bytes starting at 4 after SP", 
`@1'0` means "the single byte at SP", `@1'3` means "the byte 3 bytes after the stack pointer", 
`@2'-2` means "the two bytes starting two bytes before SP," and `@1'R0` means "the byte R0 bytes from the stack 
pointer". As a shortcut, omitting the literal and quote means the same as `1'`.

A diagram may help you understand: 
```
; Here's a section of the stack.
FE FD FE FF 00 01 02 03 04 05 06
            ^^SP

> @1'0  = 0x00
> @2'0  = 0x0001
> @5'0  = 0x0001020304
> @2'3  = 0x0304
> @2'-1 = 0xFF00
> @6'-3 = 0xFDFEFF000102
> @1'-5 = 0xFE
> @-5   = 0xFE
```

Trying to read a value that is out of bounds will saturate at -128 or 127. So, `@1'127` points to the same thing as 
`@1'100000`. Trying to read across the bounds will return 0 for bytes out of bounds. So, if `@1'127` = 0xFF,
`@4'127` = 0xFF000000.

You can't use a negative literal. And no, you can't go `@@R0` to index twice.

You can directly write to SP, but it is discouraged because it's very easy to cause subtle bugs. Instead, there are
several helpful opcodes to interact with the stack pointer and stack indirectly, such as `PUSH`, `POP`, `CALL`, 
and `RET`.

### Data Interface

One of your computer's data interfaces. In assembly, they are written `D0`, `D1`, `D2`... etc.

### External Location

This refers to some data location not in the CPU or its registers.

Using an Immediate Value as an External Location will read/write at that location in the CPU's memory.

Using a Data Interface as an External Location will read/write at that interface.

### Immediate Value

A value that can be gotten immediately (aka, without interacting with anything external).

This means a literal, a register, or a stackvalue.

## Constants

It's often useful to store a constant value. You can set a value by writing `$NAME = <LITERAL>` in your code.
From that point in the compilation of the program onwards, you can use `$NAME` in place of a literal, and the value 
will be put in its place.

You can also use this as a *label*. By writing `$LABEL:`, you assign the *memory address of the next opcode* to 
`$LABEL`. Generally these are used with jump instructions.

## List of Opcodes

In alphabetical order, even!

Documentation for each opcode uses these abbreviations:

| Name | Abbreviation |
| ---- | ------------ |
| Register | `R` |
| Immediate Value | `IV` |
| External Location | `XL` |
| Jump Location | `J` |

After the abbreviation there is a number. This is just its index in the list of arguments, to make it easier to 
understand. Note that `R0` does not necessarily mean Register #0! It just means "the register in argument position 0".

Jump Locations and Immediate Values mean the same thing. Each is used when its semantic meaning would make more sense 
in this documentation, but they are interchangable to the CPU.

* [`ADD R0 IV1`](#ADD)
* [`AND R0 IV1`](#AND)
* [`CALL J0`](#CALL)
* [`COPY IV0 XL1 XL2`](#COPY)
* [`DEC R0`](#DEC)
* [`EMERGENCY`](#EMERGENCY)
* [`INC R0`](#INC)
* [`INV R0`](#INV)
* [`JMP J0` and `Jcc IV0 J1`](#Jcc)
* [`MOV IV0 R1`](#MOV)
* [`MOVK IV0 R1`](#MOV)
* [`NEG R0`](#NEG)
* [`NOP`](#NOP)
* [`NOT R0 IV1`](#NOT)
* [`POP R0`](#POP)
* [`PUSH IV0`](#PUSH)
* [`QUERY IV0 R1`](#QUERY)
* [`READ IV0 XL1 R2`](#READ)
* [`RET`](#RET)
* [`SHL R0 IV1`](#SHL)
* [`SHR R0 IV1`](#SHR)
* [`SHRU R0 IV1`](#SHRU)
* [`SUB R0 IV1`](#SUB)
* [`SWP R0 R1`](#SWP)
* [`WRITE IV0 IV1 XL2`](#WRITE)

### ADD

`ADD R0 IV1`: Calculate R0 + IV1, and store the result in R0.

This works with signed and unsigned numbers (thanks, 2s complement!).

Sets the math flags and move flags.

### AND

`AND R0 IV1`: Calculate the logical AND of R0 and IV1 and store the result in R0.

You may know this as the `&` operator.

Sets the move flags.

### CALL

`CALL J0`: Push IP onto the stack, increment SP, and jump to J0.

This is useful with `RET`. You can use `CALL` to go to a subroutine and `RET` to return to whence you came.

### COPY

`COPY IV0 XL1 XL2`: Copy IV0 bytes from XL1 and write them to XL2.

### DEC

`DEC R0`: Subtract 1 from R0.

Sets the math flags.

### EMERGENCY

`EMERGENCY`: Causes the CPU to have an emergency.

### INC

`INC R0`: Add 1 to R0.

Sets the math flags.

### INV

`INV R0`: If R0 is 0, set it to 1. Else, set it to 0.

### Jcc

The various types of jump.

* `JMP J0`: Jump to J0. (Incidentally, this is the same as `MOV J0 IP`.)
* `JZ IV0 J1`: Jump to J1 if IV0 is 0.
* `JNZ IV0 J1`: Jump to J1 if IV0 is not 0.
* `JGZ IV0 J1`: Jump to J1 if IV0 is more than 0, considering IV0 as signed.
* `JLZ IV0 J1`: Jump to J1 if IV0 is more than 0, considering IV0 as signed.

### MOV

`MOV IV0 R1`: Copy the value in SV0 to R1.

Sets the move flags.

### MOVK

`MOVK IV0 R1`: Copy the value in IV0 to R1. If IV0 is smaller than R1, keep the most significant bits of R1 while
overwriting the least significant bits.

Example:

```
; To start:
R0: 0x11223344

> MOVK 0xFF R0
R0: 0x112233FF

> MOV 0xAA R0
R0: 0x000000AA
```

Sets the move flags.

### NEG

`NEG R0`: Negate the value of R0: negative becomes positive and positive becomes negative. 0 stays the same.

Sets the math flags. It usually sets them to 0, but if you call `NEG` when the register is at its most negative 
value, the register will remain the same and `OF` will become 1. This is for complicated math reasons.

### NOP

`NOP`: Do nothing. This is occasionally useful. 

It's also really easy to implement.

### NOT

`NOT R0`: Calculate the logical NOT of R0 and store the result in R0.

You may know this as the `!` or `~` operator.

### OR

`OR R0 IV1`: Calculate the logical OR of R0 and IV1, and store the result in R0.

You may know this as the `|` operator.

### POP

`POP R0`: Copy the top of the stack to R0, and increase the stack pointer by the number of bytes written.

Note this does not reverse the order of the bytes or clear the old values:

```
; Here is our stack, with higher addresses to the right
01 23 45 67 89 AB CD EF ...
               ^^SP

; If R0 is 4 bytes wide:
> POP R0
01 23 45 67 89 AB CD EF ...
   ^^SP
; R0 = 0x456789AB
; and NOT 0xAB896745
```

### PUSH

`PUSH IV0`: Push the contents of IV0 onto the stack, and increase the stack pointer by the number of bytes written.

### QUERY

`QUERY IV0 R1`: Query the motherboard and CPU for information.

The query given is determined by IV0, and may read information from R1. The result is written back to R1.

<!-- sorry for the horridly long lines, markdown doesn't like line breaks in table cells. -->
| `IV0` | Query Executed |
| --- | --- |
| `0x00` | Return the number of CPUs attached to the computer. |
| `0x01` | Return which group of CPUs this executes in. In other words, CPUs lower than this will always execute before, and CPUs higher will always execute after. All CPUs with the same number are executed in a random order. (See the [CPU block](Computer%20Components#cpus) for more info.) |
| `0x02` | Return how many other CPUs are in this group. |
| `0x03` | Return the number of external registers this CPU can see (except for registers extending IP and SP). |
| `0x04` | Read R1, and return how many separate registers this CPU considers to have that index. For example, if R1 is `4`, this returns the number of registers `R4` may refer to, which may be 0. |
| `0x05` | Return how many RAM blocks this CPU can access. |
| `0x06` | Return how many EXRAM blocks this CPU can access. |
| `0x07` | Return how many ROM blocks this CPU can access. |
| `0x08` | Return how many RAM blocks this CPU can access. |
| `0x09` | Return how many data interfaces this CPU can access. |
| `0x0A` | Read R1, and return how many separate data interfaces this CPU considers to have that index. (See `0x04`.)
| `0x0B` | Return the absolute position SP points to in memory. |
| `0x0C` | Return the number of Overclocks attached to the computer. |
| `0xFF` | Return a random unsigned number between 0 and R1. |

An invalid query ID will leave R1 unchanged.

Sets the move flags (for putting the result back in R1).

### READ

`READ IV0 XL1 R2`: Copy IV0 bytes from XL1 and store them to R2.

For example, imagine we have a computer with a 64-bit R0 and R1, connected to a tape drive via D0:

```
; To start:
R0: 0x0 | R1: 0x2
12 34 56 78 9A BC DE FF ...
^^

> READ R1 D0 R0
R0: 0x1234 | R1: 0x2
12 34 56 78 9A BC DE FF ...
      ^^

> MOV 4 R1
R0 : 0x1234 | R1: 0x4

> READ R1 D0 R0
R0: 0x56789ABC | R1: 0x4
12 34 56 78 9A BC DE FF ...
                  ^^
```

Sets the move flags.

### RET

`RET`: Pop the stack into IP and decrement SP.

This is usually used along with `CALL` unless you're doing something *really* weird (ROP, anyone?).

### SHL

`SHL R0 IV1`: Shift R0 to the left (`<<`) by IV1 bits.

### SHR

`SHR R0 IV1`: Shift R0 to the right (`>>`) by IV1 bits, with sign extension.

### SHRU

`SHRU R0 IV1`: Shift R1 to the right (`>>`) by IV1 bits, without sign extension.

### SUB

`SUB R0 IV1`: Calculate R0 - IV1, and store the result in R0.

This works with signed and unsigned numbers (thanks, 2s complement!).

Sets the math flags and move flags.

### SWP

`SWP R0 R1`: Swap the values of R0 and R1.

Sets the move flags.

### WRITE

`WRITE IV0 IV1 XL2`: Copy IV0 bytes from IV1 and write them to XL2.

Sets move flags.
