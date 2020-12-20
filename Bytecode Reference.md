This is an ADVANCED TOPIC. You probably don't need to worry about it.

Internally, your XRAM blocks just contain bytes. This document describes how your CPU reads and interprets those
bytes.

Each instruction begins with one byte for the opcode, and zero or more arguments. Each argument begins with one byte
for the header, which tells the CPU what kind of opcode it is and how many more bytes need to be read to complete
it. Once the CPU has read all the arguments that the opcode requires, it executes the instruction and moves its IP
forward.

## Opcodes

Any byte not in this table is an *illegal opcode,* and executing one is undefined behavior. (This means there are no
guarantees on what might happen. It might have an emergency, halt forever, write random bytes places, summon stacks
of diamonds, etc.)

<!-- What it will probably actually do is call an emergency, unless we want to have some easter eggs -->

| Byte | Opcode |
| --- | --- |
| `0x00` | `NOP` |
| `0x10` | `MOV` |
| `0x11` | `MOVK` |
| `0x12` | `SWP` |
| `0x18` | `READ` |
| `0x19` | `WRITE` |
| `0x1A` | `COPY` |
| `0x1B` | `PUSH` |
| `0x1C` | `POP` |
| `0x30` | `ADD` |
| `0x31` | `SUB` |
| `0x40` | `INC` |
| `0x41` | `DEC` |
| `0x42` | `NEG` |
| `0x43` | `NOT` |
| `0x48` | `SHL` |
| `0x49` | `SHR` |
| `0x4A` | `SHRU` |
| `0x50` | `JMP` |
| `0x51` | `JZ` |
| `0x52` | `JNZ` |
| `0x53` | `JGZ` |
| `0x54` | `JLZ` |
| `0x58` | `CALL` |
| `0x59` | `RET` |
| `0xF0` | `QUERY` |
| `0xFF` | `EMERGENCY` |

Note that:
* `0x10-0x1F` are related to moving bytes
* `0x30-0x4F` are related to math, with `0x30-0x3F` being arithmetic and `0x40-0x4F` being bit twiddling
* `0x50-0x5F` are jumps
* `0xF0-0xFF` interact with the computer more directly

## Arguments

A given byte pattern may be interpreted differently depending on the argument type the CPU is expecting.

### When expecting a register

If the byte starts with a 1, it is an indexed register. The remaining bytes are the index.

If the byte starts with a 0, it is a special register:
* `0b00000000`: `NIL`
* `0b00000001`: `IP`
* `0b00000010`: `SP`
* `0b00000011`: `FLAGS`
* Otherwise: call an emergency

Examples:

* `0b10000000`: R0
* `0b10000001`: R1
* `0b10101010`: R42
* `0b00000000`: NIL
* `0b00000010`: SP

### When expecting an immediate value / jump location

If the byte starts with `01`, it is a literal. The remaining 6 bits have the length, in bytes, of the literal. Read that
many more bytes.

If the byte starts with `001`, it is a stackvalue. The lower 4 bits have the length (the bit between them is
ignored). Read one more byte as an IV to see the offset. If that byte is also a stackvalue, have an emergency.

Otherwise, then it is a register. See above for details.

Examples:

* `0b01000001`: read 1 more byte as a literal
* `0b01111111`: read 64 more bytes as a literal
* `0b00100001`: `@1'` + something (read the next byte to find out what)
* `0b10100001`: R33
* `0b00000001`: IP
* `0b11111111`: R127

### When expecting an external value

If the byte starts with a 1, then it is a data interface. The remaining 7 bytes have the index of the interface.

If the byte starts with `01`, then it is an address in memory; read a literal. See above for details.

If the byte starts with `00`, it is illegal and an emergency is called.

## Examples

All these numbers are in hex.

`30 80 40 0A`:
* `30`: Opcode `ADD`
* `80`: Expecting a register, so R0
* `41`: Expecting an IV, so read 1 more byte
* `0A`: Literal 10. End instruction.
    * This means `ADD R0 10`.

`31 80 81 54 80 42 0C FF`:
* `31`: Opcode `SUB`
* `80`: Expecting a register, so R0
* `81`: Expecting an IV, so R1. End instruction.
* `54`: Opcode `JLZ`
* `80`: Expecting an IV, so R0
* `42`: Expecting an IV, so read 2 more bytes. End instruction.
* `0C FF`: Literal 3227
    * This means `SUB R0 R1` then `JLZ R0 3277`.
