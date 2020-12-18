When a CPU tries to do something it can't do, it raises an emergency.

When an emergency happens, the CPU stops waiting (if it was waiting) and resets the instruction pointer.
Usually, an emergency simply resets the instruction pointer to 0. However, if there is an Emergency Executable Memory
Block on the computer, the IP will be set to the beginning of that block's memory. If there are many, it will pick
the closest one. If there is a distance tie, it picks at random.

Emergencies happen:

* when a CPU tries to do something in a region of memory where it is invalid, like executing outside of a XRAM region
* when trying to read/write across the boundary of a memory block 
* after the `EMERGENCY` opcode is executed.