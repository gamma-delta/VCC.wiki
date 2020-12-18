To a CPU, all the memory in a computer is one giant address space. First comes the Executable Memory Blocks, then
the Emergency Executable Memory Blocks, then the Read-Only Memory blocks, and finally the Memory Blocks.

Imagine the following computer:

```
@123AB | Legend
#   zC | #: Motherboard
     D | @: CPU
       | Numbers: Memory Blocks
       | Letters: Executable Memory Blocks
       | z: Read-Only Memory block
```

Remember,

* XRAM is 256/0x100 bytes each
* RAM is 65,536/0x010000 bytes each
* ROM is 1,048,576/0x100000 bytes each

To this CPU:

* `A` takes up `0x000000 - 0x0000FF`
* `B` takes up `0x000100 - 0x0001FF`
* `C` takes up `0x000200 - 0x0002FF`
* `D` takes up `0x000300 - 0x0003FF`
* `z` takes up `0x000400 - 0x1003FF`
* `1` takes up `0x100400 - 0x1103FF`
* `2` takes up `0x110400 - 0x1203FF`
* `3` takes up `0x120400 - 0x1303FF`
* `4` takes up `0x130400 - 0x1403FF`

for a total 0x130400 or 1,246,208 bytes.

## Memory Limitations

* XRAM can be read, written, and executed.
* RAM can be read and written.
* ROM can be read.

Trying to do an operation that is not supported results in an Emergency.

You *cannot read or write over a boundary in one operation,* lest an Emergency get called. This might happen when 
interpreting an instruction *or* executing it.

Instructions can bridge two XRAM blocks, but only between parts. You can't split a literal in half, but you can have
the opcode on one block and the arguments on the next.
