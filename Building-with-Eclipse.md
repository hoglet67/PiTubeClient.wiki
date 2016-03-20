Plug In [Gnu ARM Eclispe](http://gnuarmeclipse.github.io/)

1. Set up a project in the PiTube Client Directory
2. Exclude directories with source code not being built for the ARM (Pandora, Tools)
3. C/C++ Build->Settings->Target Processor FAMILY:arm1176jzf-s ARCH:armv6zk INST:ARM FP_ABI: Hard FPU_TYPE: vfp
4. C/C++ Build->Settings->Linker->General Tick "Do not use standard libraries"
5. C/C++ Build->Settings->Linker->General Script files: "../bare-metal/rpi.ld"
6. C/C++ Build->Settings->Linker->Libraries m (Maths Library)
7. C/C++ Build->Settings->Linker->Misc. 
8. C/C++ Build->Settings->Build Steps (TAB) COMMAND="arm-none-eabi-objdump -d -S "PiTubeClient.elf"  >"Pi.dis" DESC="Make Disassembler Listing"
9. C/C++ Build->Settings->Cross ARM GNU Create Flash Image change All Options "-O binary "PiTubeClient.elf" COMMAND "${COMMAND} ${FLAGS} ${OUTPUT_FLAG} kernel.img"