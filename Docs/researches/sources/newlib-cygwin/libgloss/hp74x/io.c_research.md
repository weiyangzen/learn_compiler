# Research: sources/newlib-cygwin/libgloss/hp74x/io.c

## Purpose
HP PA-RISC board I/O and syscall glue using PDC/IODC console services and a simple heap allocator. HP PA-RISC HP 9000/74x libgloss board-support and monitor-debugger code for booting, console I/O, exception vectors, and GDB remote-stub behavior.

## Important APIs/Data Structures
Primary functions/entry labels: `print`, `putnum`, `delay`, `zylons`, `strobe`, `iodc_io_call`, `pdc_call`, `led_putnum`, `outbyte`, `inbyte`, `read`, `write`, `open`, `close`, `sbrk`, `isatty`, `lseek`, `fstat`, `getpid`, `kill`. Local macros/constants: `RAMSIZE`, `__MYPID`. Includes: `sys/types.h`, `sys/stat.h`, `errno.h`, `hppa-defs.h`.

## Control Flow
Control flow follows the local target-support role: setup functions initialize state or metadata, service functions translate newlib calls into target monitor operations, and helper routines return simple status values to the caller.

## Dependencies
Local HP PA-RISC monitor contracts dominate: PDC/IODC calls, `hppa-defs.h`, IVA/vector setup, linker symbols, and HP tool commands in the makefile. Direct includes in this file are `sys/types.h`, `sys/stat.h`, `errno.h`, `hppa-defs.h`.

## Integration Points
Integrated by the hp74x makefile into `crt0.o`, `hppa.o`, boot/test images, and the remote debugger path used by PA-RISC target firmware.

## Risks
Heap pointers rely on linker symbols and have limited collision checking, so linker-script or memory-map changes are risky.

## Test/Build Signals
The hp74x makefile has `test`, `checksum`, and `boot` targets that link `test`, produce a raw image, and manipulate an HP LIF volume.
