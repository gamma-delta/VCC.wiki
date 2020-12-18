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

One of your computer's registers. In assembly, they are written `R0`, `R1`, `R2`... etc.

There are also some special 1-byte registers that come with your CPU:

* `NIL`: Writing here does nothing, and reading from here produces 0.
* `OF` (OverFlow): This is set on math operations. It is set to 1 if the operation overflowed and 0 if it didn't.
* `UF` (UnderFlow): This is set on math operations. It is set to 1 if the operation underflowed and 0 if it didn't.
* `SM` (Squashed Move): This is set on move operations. It is set to 1 if the destination was smaller than the source
(meaning we lost some bytes) and 0 otherwise.
* `EM` (Empty Move): This is set on move operations. It is set to 1 if the destination was larger than the source 
(meaning we padded with some zeroes) and 0 otherwise.

`OF` and `UF` together are known as "the math flags." `SM` and `EM` together are known as "the move flags."

Finally, there is `IP`, the instruction pointer. Its size is determined by the number of Register Blocks attached to
your CPU.

### Data Interface

One of your computer's data interfaces. In assembly, they are written `D0`, `D1`, `D2`... etc.

### Memory Address

Putting a `*` sign before a Sized Value makes it into a memory address. This will read from memory at that point.

* `*0x1234`: the value at memory location 0x1234
* `*R0`: the value at wherever R0 points to. If R0 contains `0x4433`, this is the value at location 0x4433.
* `*D3`: read a value from Data Interface #3, and use it as an index.

Memory addresses are not sized by default; it just says where to start, not how many bytes afterwards are in your
value. You can coerce one into being sized by putting a literal after the asterisk, and a `'` to end it.
See this example:

```
Here are the first 8 bytes in the computer's memory.
Don't worry about what they contain right now; just think about
their indices.
[0] [1] [2] [3] [4] [5] [6] [7]

`*2` refers to:
[0] [1] [2] [3] [4] [5] [6] [7]
         ^---... an unsized value starting at address 2

`*4'2` refers to:
[0] [1] [2] [3] [4] [5] [6] [7]
         ^^^^^^^^^^^^^ ... these specific 4 bytes.
```

You can use multiple of these. `**8'0xBEAD` means look at address 0xBEAD, read 8 bytes, and use *that* value as an
index.

These are alternately known as references or pointers.

### Value

Any number. The opcode will only ever read from these. This can be a literal number, a register, an address
in memory, or a data interface.

### Sized Value

A Value with a known size. AKA, a literal number or a register.

### Location

Any writeable location. This can be a register, a data interface, or a memory location.

## Constants

It's often useful to store a constant value. You can set a value by writing `$NAME = <LITERAL>`. From that point in the
compilation of the program onwards, you can use `$NAME` in place of a literal and the value will be put in.

You can also use this as a *label*. By writing `$LABEL:`, you assign the *memory address of the next opcode* to 
`$LABEL`. Generally these are used with jump instructions.

## List of Opcodes

In alphabetical order, even!

Documentation for each opcode uses these abbreviations:

| Name | Abbreviation |
| ---- | ------------ |
| Value | `V` | 
| Sized Value | `SV` |
| Location | `L` |
| Register | `R` |
| Jump Location | `J` |

After the abbreviation there is a number. This is just its index in the list of arguments, to make it easier to 
understand. Note that `R0` does not necessarily mean Register #0! It just means "the register in argument position 0".

Jump Locations and Sized Values mean the same thing. Each is used when its semantic meaning would make more sense 
in this documentation, but they are interchangable. 

### ADD

`ADD R0 V1`: Calculate R0 + V1, and store the result in R0. The size of V1 is considered the same as the size of R0.

This works with signed and unsigned numbers (thanks, 2s complement!).

Sets the math flags.

### ADDS

`ADDS R0 SV1`: Calculate R0 + SV1, and store the result in R0.

Sets the math flags and move flags.

### DEC

`DEC R0`: Subtract 1 from R0.

Sets the math flags.

### EMERGENCY

`EMERGENCY`: Causes the CPU to have an emergency.

### INC

`INC R0`: Add 1 to R0.

Sets the math flags.

### Jcc

The various types of jump.

* `JMP J0`: Jump to J0. (Incidentally, this is the same as `MOV J0 IP`.)
* `JZ R0 J1`: Jump to J1 if R0 is 0.
* `JNZ R0 J1`: Jump to J1 if R0 is not 0.
* `JGZ R0 J1`: Jump to J1 if R0 is more than 0, considering R0 as signed.
* `JLZ R0 J1`: Jump to J1 if R0 is more than 0, considering R0 as signed.

### MOV

`MOV SV0 L1`: Copy the value in SV0 to L1.

Sets the move flags.

### MOVK

`MOVK SV0 L1`: Copy the value in SV0 to L1. If SV0 is smaller than L1, keep the most significant bits of L1 while
overwriting the least significant bits.

Example:

```
> To start:
R0: 0x11223344

> MOVK 0xFF R0
R0: 0x112233FF

> MOV 0xAA R0
R0: 0x000000AA
```

Sets the move flags.

### NEG

`NEG R0`: Negate the value of R0: negative becomes positive and positive becomes negative. 0 stays the same.

Sets the math flags. It usually sets them all to 0, but if you call `NEG` when the register is at its most negative 
value, the register will remain the same and `OF` will become 1. This is for complicated math reasons.

### NOP

`NOP`: Do nothing. This is occasionally useful. It's also really easy to implement.

### NOT

`NOT R0`: If R0 is 0, set it to 1. Else, set it to 0.

### SUB

`SUB R0 V1`: Calculate R0 - V1, and store the result in R0.

This works with signed and unsigned numbers (thanks, 2s complement!).

Sets the math flags.

### SUBS

`SUB R0 SV1`: Calculate R0 - SV1, and store the result in R0.

Sets the math flags and move flags.

### SWP

`SWP R0 R1`: Swap the values of R0 and R1.

Sets the move flags.

### WRITE

`WRITE SV0 V1 L2`: Copy SV0 bytes from V1 and write them to L2.

For example, imagine we have a computer with a 64-bit R0 and R1, connected to a tape drive via D0:

```
> To start:
R0: 0x0 | R1: 0x2
12 34 56 78 9A BC DE FF ...
^^

> WRITE R1 D0 R0
R0: 0x1234 | R1: 0x2
12 34 56 78 9A BC DE FF ...
      ^^

> MOV 4 R1
R0 : 0x1234 | R1: 0x4

> WRITE R1 D0 R0
R0: 0x56789ABC | R1: 0x4
12 34 56 78 9A BC DE FF ...
                  ^^
```

Sets move flags.
