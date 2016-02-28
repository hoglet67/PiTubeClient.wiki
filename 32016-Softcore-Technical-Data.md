The files core can be used in two different ways.

1) You can run a simulation on a PC for this Pandora.c acts as a main and you need to set a few options to make it useful.

You need to:
#define PC_SIMULATION
when building for the PC to force it to exit when there is an issue.

#define TEST_SUITE
Enables Udo's excellent test suite ROM

If you do not define that (preferably as part of the build system), then you get the Pandora 2.0 ROM instead.

"#define PANDORA_BASE    0xF00000"
If you enable this then you get a special build that boot straight to the ROM without needing the special hardware to patch the ROM at 0x000000 at start-up. This is experimental but probably works.

On the PC you can also
#define TRACE_TO_FILE
This put the output in a file called "PandoraTrace.txt" instead of the text scrolling off the console.

2) The other way of using the Softcore is as a 32016 CoPro

TBA.




