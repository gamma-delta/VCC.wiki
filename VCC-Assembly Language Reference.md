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

Literals can only be up to 256 bytes long. This is enough to count to 
115792089237316195423570985008687907853269984665640564039457584007913129639936. You'll be *fine.*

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

Putting a `*` sign before a Value makes it into a memory address. This will read from memory at that point.

* `*0x1234`: the value at memory location 0x1234
* `*R0`: the value at wherever R0 points to. If R0 contains `0x4433`, this is the value at location 0x4433.
* `*D3`: read a value from Data Interface #3, and use it as an index.

You can use multiple of these. `**0xBEAD` means look at address 0xBEAD, and use *that* value as an index.

These are alternately known as references or addresses.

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

Sets the math flags and move flags.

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

`MOVSOME SV0 L1`: Copy the value in SV0 to L1. If SV0 is smaller than L1, keep the most significant bits of L1 while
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

### MOVVAR

`MOV V0 R1 L2`: Copy R1 bytes from V0 to L2.

For example, imagine we have a computer with a 64-bit R0 and R1 connected to a tape drive at D0:

```
> To start:
R0: 0x0 | R1: 0x2
12 34 56 78 9A BC DE FF ...
^^

> MOVVAR D0 R1 R0
R0: 0x1234 | R1: 0x2
12 34 56 78 9A BC DE FF ...
      ^^

> MOV 4 R1
R0 : 0x1234 | R1: 0x4

> MOVVAR D0 R1 R0
R0: 0x56789ABC | R1: 0x4
12 34 56 78 9A BC DE FF ...
                  ^^
```

Sets the move flags.

### NEG

`NEG R0`: Negate the value of R0: negative becomes positive and positive becomes negative. 0 stays the same.

Sets the math flags. It usually sets them all to 0, but if you call `NEG` when the register is at its most negative 
value, the register will remain the same and `OF` will become 1. This is for math reasons.

### NOP

`NOP`: Do nothing. This is occasionally useful. It's also really easy to implement.

### NOT

`NOT R0`: If R0 is 0, set it to 1. Else, set it to 0.

### READ

`READ SV0 D1 L2`: Read SV0 bytes from D1 and save it to L2.

Sets move flags.

### READS

`READS D0 R1`: Read a number of bytes from D0 equal to the size of R1 and save it to R1.

### SUB

`SUB R0 V1`: Calculate R0 - V1, and store the result in R0.

This works with signed and unsigned numbers (thanks, 2s complement!).

Sets the math flags and move flags.

### SUBS

`SUB R0 SV1`: Calculate R0 - SV1, and store the result in R0.

Sets the math flags and move flags.

### SWP

`SWP R0 R1`: Swap the values of R0 and R1.

Sets the move flags.

### WRITE

`WRITE SV0 D1 L2`: Copy SV0 bytes from D1 and write them to L2.

Sets move flags.

### WRITES

`WRITES R0 L1`: Copy all the bytes from R0 and write them to L1.
