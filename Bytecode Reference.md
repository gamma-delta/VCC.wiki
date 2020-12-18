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
| `0x12` | `READM` |
| `0x13` | `WRITEM` |
| `0x14` | `READD` |
| `0x15` | `WRITED` |