The essential parts of a computer are:
* Exactly one Motherboard Block, which serves as the controller and clock.
* 1 or more CPUs, which each have one thread of execution. You probably need just 1 for now.
* 1 or more registers, which can hold data. Arithmetic operations only work on registers.
* 1 or more Executable Memory Blocks, where your program goes.
* 1 or more Read-Only Memory Blocks, where the program's memory goes.

You might also want some peripherals:
* ROM Blocks, which have read-only memory. (AKA, it can't be written to by the computer.)
* Data Interface, which is used to read and write to redstone and other computers.
* Redstone Interrupt, which brings the computer's IP to a specific point when it is powered.
* Tape Drives and Hard Drives, which store data outside of a computer.
* Overclock, which makes your computer run EVEN FASTER.

If you want to work with things that aren't integers, you will want:
* Floating Point Registers, which are like registers but hold 64-bit floating-point numbers.
* Floating Arithmetic and Logic Units, which do math on floating point numbers

To have some prettier output:
* Printers print stuff out... of course.

And finally, if your computer gets very large you may want some Connection Chassis to wire it all together.

## Motherboard Block

Each computer must have exactly one Motherboard.

Every time the Motherboard receives a redstone signal, the computer does one tick. (Specifically, on a rising edge.)
With a normal redstone clock, this means the fastest you can tick a computer is one every 2 redstone ticks, or five 
hertz. (Hertz, aka Hz, means "times per second.") With some zero-tick shenanigans you can get that up to 10Hz.

You can also install Overclocks on your computer. Each one makes your computer run once per tick (20Hz). If you have
multiple, it makes your computer that many times per game tick. So, ten overclocks = 200Hz.

The middle-end laptop I am typing this on runs at 2 gigahertz. If you wanted your VCC computer to run that fast, you
would need one hundred million Overclocks.

Please do not do this.

(Also, the motherboard is nearly the only tile entity in the whole computer! The whole state of the computer is stored
in here.)

## CPUs

Every time the computer's clock ticks, each CPU executes one instruction.

The order in which the CPUs execute is based on their *taxicab distance to the motherboard*. If two CPUs are
equally close, they are chosen at random. For example, imagine the following computer.

```
    A    | Legend
B....C   | Letters: CPUs
    .    | #:       Motherboard
  D.#E   | .:       Connection Chassis
```

Every clock cycle, E executes first, then D, then A and C (chosen at random), and finally B.

Internally, each CPU has what is called the "instruction pointer"/IP (or sometimes "program counter"/PC, but I prefer
IP because it doesn't mix up with PC as in Personal Computer). It holds the location in memory of the instruction about
to be executed. Every clock cycle the CPU reads the memory there, executes it, and moves its IP forward however many
bytes it needs to.

By default, a CPU only has an 8-bit instruction pointer, meaning it can execute 256 bytes worth of instructions.
(Note this does not mean 256 instructions; an instruction is usually more than a byte.) By putting a register next to
a CPU with its side facing the CPU, the CPU gets 8 more bits of instruction pointer. So, two registers can execute
`2^(8*2) = 65,536` bytes, and three can execute `2^(8*3) = 16,777,216` bytes. 

## Registers

A register (also known as an *accumulator*) cannot store very much information. In fact, each register block only holds 
8 bits. That's enough to count to 255.

What registers *can* do is math. In order to do any sort of math, your numbers must be loaded into registers. You
cannot do any math in your computer's memory.

Registers can be placed in different directions (like logs). Registers placed side-by-side combine into one GIANT
register, each adding 8 bits to the size of the register. Registers placed top-to-bottom don't combine. If registers
were logs, they would connect if their bark is touching, but not if their stems are. (This is the opposite of how trees
work.)

So, 4 registers together form one 32-bit register (8*4). Eight registers form one 64-bit register, and so on. 
There is no limit to the size of a register. 

Trying to write too few bits to a register zeroes the most significant
bits and writes to the least significant. Trying to write too many bits to a register keeps only the least 
significant bits. (If you don't understand what this means, don't worry about it and always write the right number
of bits to your registers.)

Registers are indexed by the *taxicab distance to the motherboard of their closest block.* This is also their name:
the letter R plus their index.
For example: 
```
11   00        | Legend
11...# 2    3  | Number: Register
     . 222.33  | #:      Motherboard
     ... 2     | .:      Connection Chassis
```

Note how, although R2's closest block is only 1 block away from the motherboard, it comes after R1 because R1 is only
3 chassis away but R2 is 4. R0 has 16 bits, R1 has 32 bits, R2 has 40 bits, and R3 has 24 bits.

A computer can only use 256 separate registers (but each of those registers can be as large as you like).

...Okay, maybe there's *some* limit to register size, like render distance. But no practical limit.

I guess if you fill the default 12-chunk render distance with a layer of registers, that would be 625 chunks, which is
160,000 registers, which would be one giant 160 kilobyte register. That's enough memory to hold about one second of 
music.

Please do not do this.

## Executable Memory Blocks

Your computer's program is stored on Executable Memory Blocks, or XRAM Blocks for short. 

As a safety measure, if a CPU's IP is pointing outside of an executable memory block and it tries to execute, it will
instead halt. (This is basically the only safety measure in this mod.)

Each XRAM holds 256 bytes of memory. (Note that's also how many bytes a CPU can execute without
the IP extended by registers.) This is not very much memory. You probably want many XRAM blocks.

To get your program onto one of these, use a punch card. Each punch card also holds 256 bytes of memory. How convenient.

Each CPU indexes XRAM blocks by their *taxicab distance to the CPU*.
When a computer is started, each CPU's IP starts at the beginning of its first XRAM block. If the IP is higher than the 
size of that XRAM block, it executes the next one, and so on. If two are equidistant, it picks at random which it will
execute from every instruction. If its IP is too high for any XRAM block, the CPU will have an emergency.
See the following example:

```
#....   | Legend
0  12   | Numbers: CPUs
A  DF   | Letters: XRAM
B  E    | #:       Motherboard
C       | .:       Connection Chassis
``` 

Pretend these CPUs have long enough instruction pointers to index everything. (Maybe there's registers above and
below them where you can't see.)

* CPU0 will execute A, B, C, D, E/F randomly, and then back to A.
* CPU1 will execute D, E/F, A, B, C, and back to D
* CPU2 will execute F, D, E, A, B, C, and back to F

Note that "picks at random" does not mean "picks an XRAM and sticks to it," it means "randomly picks every time it 
executes." So in this example, CPU 0 might execute from E, then from F a couple times, and then from E again, until it's
IP is high enough to land it squarely back at A.

Note this also means you probably want a Jump instruction at the end of each group of XRAM to prevent these shenanigans.

There are also *emergency executable memory blocks* or EXRAM blocks. When a CPU has an emergency, if there is an EXRAM
block on the computer, instead of setting its IP to 0 it will set its IP to the beginning of the closest EXRAM block.
If there are multiple it will pick one at random. It is otherwise exactly the same as an XRAM block.

## Memory Blocks

Memory blocks (aka RAM blocks) are just like Executable Memory Blocks, but they can't be executed. In return, they each
hold 65,536 bytes of memory, so it requires 16 bits to index into one. (65,536 bytes is 16 KiB. This document takes
more than 16 KiB. Ouch.)

You can't manually change the contents of a memory block; only your computer can do that.

Memory blocks are indexed by their taxicab distance from the CPU, and if two are equidistant, each read/write goes to
a random one. You know the drill. You read the section on exceutable memory blocks 
([right?](#executable-memory-blocks)).

When a computer is powered off, the memory of all memory blocks becomes 0.

## Read-Only Memory

Read-Only Memory Blocks (aka ROM blocks) are just like Memory Blocks (which are just like Executable Memory Blocks), but
the computer cannot write to them, only read from them.

In return, these hold 1,048,576 bytes, or the same as 16 Memory Blocks, or about a megabyte.
You need 20 bits to index into one of these.

Three ROM Blocks are enough to hold original Doom. If anyone gets Doom to run on a VCC computer I will be
incredibly impressed.

You can load data onto one of these with a Floppy Disk, which also holds 1 MiB (without enchants).

These keep their data when the computer is powered off.

## Data Interface

A Data Interface is used to read and write data to other computers and devices. They are used along with a CPU's 
`READ` and `WRITE` instructions. (Read more about them on the page about the assembly language.)

Data Interfaces are *blocking*. This means if a CPU tries to write to a Data Interface, it will wait until something
accepts that data, and if it tries to read from a Data Interface, it will wait until something gives it data.

CPUs index Data Interfaces via their taxicab distance from the CPU, and ties are random, etc.
A CPU can only use 256 different interfaces.

Data Interfaces each have one "hot" side; this is the side where the data moves through.

* If a Data Interface faces air or something else that doesn't transfer redstone power, reading or writing anything to
it will halt forever.
* If a Data Interface faces a piece of redstone, it will interact with the redstone. If anything but a 0 is written to
the interface, it will keep the redstone on until a 0 is written. If data is read from the interface, it will return
the strength of the redstone (0-15). 
* If a Data Interface faces a comparator and data is written to the interface, the comparator will output the value
written, with anything larger than 15 saturating and staying at 15. (These are always considered unsigned).
* If two Data Interfaces face each other, they can read and write to each other, even across different computers.
* If a Data Interface faces a data side of a storage drive, it will read and write to that place. If it faces a control
side, it controls the storage drive. Read more about it in the section on storage drives.

You can "un-stick" CPU's waiting on a data interface by shift-right clicking the data side with an empty hand. If the
CPU was trying to write, it will discard the value and continue. If the CPU was trying to read, it will read a 0.

## Redstone Interrupt

When a redstone interrupt receives a rising edge signal, it immediately sets the IP of the closest CPU to the value 
it was powered with. If the CPU was waiting on something, it stops waiting.
 
If two CPUs are equally close, it chooses which one to interrupt randomly. (You've seen this song and dance before.)

## Storage Drives
 
Storage drives can hold an incredible amount of data outside of a computer, but accessing it can be slow.

Storage drives must be interacted with through a pair of Data Interfaces, placed on two of its faces.
The sides of the drive ("R/W sides") are used to read and write the data, and the top and bottom of the drive ("Control 
sides") are used to change the position the data is read and written to.

If multiple reads/writes are done to any side of a drive at the same time, the order in which it handles them is random.

Drives all have a read/write "head". Reading and writing to the R/W side takes the data at that position, and then 
moves the head forward by that much. Writing to the Control side moves the head by that much. Reading from the
control side gives the absolute position of the head. Reads and writes to the R/W sides block while the head is moving.
Writes to the Control side also block, but reads succeed fine, with the current position of the head.

For example:

```
Here we have a brand-new drive with 16 bytes of storage. All the storage is 0, 
and the R/W head is at the beginning.
These use hexadecimal numbers. Give that a google if you don't know what it means.

> To start...
00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
^^

> Write 0x1234, says the R/W side!
12 34 00 00 00 00 00 00 00 00 00 00 00 00 00 00
      ^^

> Write 0xDEADBEEFF00DBABE, says the R/W side!
12 34 DE AD BE EF F0 0D BA BE 00 00 00 00 00 00
                              ^^

> Move -5, says the Control side!
12 34 DE AD BE EF F0 0D BA BE 00 00 00 00 00 00
               ^^

> Read 7 bytes, says the R/W side!
> The drive emits EF F0 0D BA BE 00 00.
12 34 DE AD BE EF F0 0D BA BE 00 00 00 00 00 00
                                    ^^

> Move +300, says the Control side!
> This is too far! So the head stops at the end, as far as it can go.
12 34 DE AD BE EF F0 0D BA BE 00 00 00 00 00 00
                                             ^^

> Write 0x5678, says the R/W side!
> The drive can't write out of bounds! It keeps only the least-significant part of what it is told to write.
> The 56 is discarded.
12 34 DE AD BE EF F0 0D BA BE 00 00 00 00 00 78
                                             ^^

> Read from Control side!
> The drive is at position 15, so it returns 15 (or 0xF).
> Nothing else changes.
12 34 DE AD BE EF F0 0D BA BE 00 00 00 00 00 78
                                             ^^
```

There are three tiers of storage drive:

* **Tape Drives** index slowly, but can read and write quickly. They are also the cheapest.
* **Floppy Drives** move anywhere in a second, and read/write faster than a tape drive. Their storage is based 
on the number of floppy disks in them, and you can remove and replace disks as well.
* **Mystery Science Trickery 3000 Drives** read and write to your computer's filesystem, to a folder inside your .minecraft
folder. (They can't write outside of that, don't worry!) However, they read data very slowly.

### Tape Drives

Tape drives hold 4 MiB. The head moves at 3277 bytes per tick. 3277 bytes of data can be accessed per read/write 
operation. This means it takes about one minute to read an entire tape if you read once every tick.

The tape is removable. Writes to a tape drive without a tape in it fail. Reads from a tapeless drive return 0.

You can also put a tape drive in a minecart, and access its data when it is on an Activator Rail. The R/W Sides are
accessed by putting a Data Interface next to the rail, and the Control Side is accessed by a Data Interface under the
rail pointing up.

You might find tapes with interesting data on them in dungeons.

### Floppy Drives

Floppy drives are based on the storage of the floppy disks in them. It can hold up to 8 floppy drives.

The head moves anywhere in exactly 1 second. (Note this means if your computer ticks very fast, you will probably have
to wait.) (Also note this means, if you need to rewind one byte, you have to wait one second. Think about using a tape
drive for whatever it is you want to do.) It can read 4 kibibytes every operation.

A floppy drive's head can index 2^64 bytes. If there are no floppy drives there, reading does nothing and writing
returns 0. Note this means if you get really wild enchants on your floppy drives, you might not be able to use all
of the floppy drive.

### Mystery Science Trickery 3000 Drives

Mystery Science Trickery 3000 Drives (MST3K Drives) read and write to (a subset of) your filesystem.

Shift-right click on a MST3K Drive with an empty hand to switch it between "world" and "global" mode. World Mode uses 
the `vcc` folder inside your current world. Global Mode uses the `vcc` folder in your `.minecraft` directory.

Set the filepath to be written to by shift-right clicking on it with a punch card. The punch card should contain a
string with the filepath. Folders work, with both Windows and Unix separators supported. If the filepath is bad
for some reason (it tries to use a global path or `..` to escape out of the sandbox, has invalid characters,
etc) the drive will emit some red smoke.

WARNING: I do my best to make sure there are no ways to use this maliciously. However, please remember that this mod
(and Minecraft in general) has ABSOLUTELY NO WARRANTY. If this mod manages to write outside of the sandboxed folders,
I will be sad, but I am not required to help you. Please do not get mad at me.

The drive seeks to anywhere in one tick. It can read up to 1 kibibyte every operation.

## Floating Point Registers

A floating-point number is a fancy word for a specific way to work with non-integer numbers on a computer. Just like
in real life, your VCC computer requires special equipment to work with floating-point numbers.

Floating point numbers aren't anything special; they're just 8 bytes each (or a `double`). But, a number has to be in 
a Floating Point Register in order to do any math on them.

Floating Point registers work just like normal registers, but they don't combine into larger registers.

To do math on them, you will need a Floating Arithmetic and Logic Unit.

## Floating Arithmetic and Logic Unit

Floating Arithmetic and Logic Units, aka FALUs, do math on floating-point numbers.

Floating-point arithmetic is more expensive than normal arithmetic. To execute a floating-point operation, you must
call either `FALUB` or `FALUN`, for FALU-Blocking or FALU-Nonblocking, with three floating-point registers and an 8-bit
number indicating which operation you want to happen. The operation will happen on the first two registers (`A` and 
`B`), and the result is placed in the last register after a certain number of clock cycles. The blocking version waits
until the operation is done, and the non-blocking version continues execution, with the register being overwritten 
later.

FALUs get ticked by the motherboard's clock in order as if they were a CPU.

```
Numbers: FALUs
Letters: CPUs
#...1..A..2..B
```

In this example, every tick FALU 1 will execute, then CPU A, then FALU 2, then CPU B.

See the VCC assembly language guide for more information, including what the operations do.

## Printer

Printers are strange and temperamental artifacts.

There are two types of printers. 

* Animated Quills are feathers imbued with a spark of life and trained how to listen to Data Interfaces. They require
ink and paper. You can buy them from priests.
* Bamblaze Printers use the fiery heat of a blaze rod and the fecundity of the jungle's bamboo to automatically
grow bamboo into paper and scorch it black. Practically speaking this means you don't need to supply it with ink
or paper.

Both of them interface with a computer in the same way; a Data Interface on its back. Writing data to that interface
as UTF-8 data prints it out. (Invalid UTF-8 is replaced with the � character.)

The paper will break off as an item:
* Once it reaches 24 columns or
* The printer is sent `0x0` or
* The player shift-right clicks the printer.

## Connection Chassis

This doesn't do anything by itself, but it connects your computer together.

Computer components only become part of a computer if their faces are touching. You can use connection chassis to
extend your computer's size and access far-away components.
