The files core can be used in two different ways.

1) You can run a simulation on a PC for this Pandora.c acts as a main and you need to set a few options to make it useful.

The following defines are available at the time of writing:

### TEST_SUITE
Enables Udo's excellent test suite ROM, without this you will get the Pandora 2.0 ROM instead.

### PANDORA_BASE = 0xF00000
If you enable this then you get a special build that boot straight to the ROM without needing the special hardware to patch the ROM at 0x000000 at start-up. This is experimental but probably works.

# PC Flags
### PC_SIMULATION
Used when running the software on a classic operating system such as Windows or Linux. 

### TRACE_TO_FILE
This put the output in a file called "PandoraTrace.txt" instead of the text scrolling off the console.

### SHOW_REG_WRITES
You can show what an instruction writes to a register.

### SHOW_STACK
You can see the changes to the address in the stack pointer and the line of code where it happened.

### TRACE_WRITE
You can see all the writes to the 32016 Virtual RAM.









