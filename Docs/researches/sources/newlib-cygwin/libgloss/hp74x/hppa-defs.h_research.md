# Research: sources/newlib-cygwin/libgloss/hp74x/hppa-defs.h

## Purpose
Assembler/C macro map for PA-RISC general, space, and control registers plus firmware call constants. HP PA-RISC HP 9000/74x libgloss board-support and monitor-debugger code for booting, console I/O, exception vectors, and GDB remote-stub behavior.

## Important APIs/Data Structures
Key macros/constants: `OPT_PDC_CACHE`, `OPT_PDC_ADD_VALID`, `OPT_PDC_CHASSIS`, `OPT_PDC_IODC`, `IODC_CONSOLE_OUT`, `IODC_CONSOLE_IN`, `PGZ_MEM_PDC`, `PGZ_CONSOLE_STRUCT`, `CALL_PDC`, `putDebugChar`, `getDebugChar`, `MAX_BUS_CONVERTERS`, `MAX_LAYERS`, `IO_CONSOLE_INPUT`, `IO_CONSOLE_OUTPUT`, `gr0`.

## Control Flow
Control flow follows the local target-support role: setup functions initialize state or metadata, service functions translate newlib calls into target monitor operations, and helper routines return simple status values to the caller.

## Dependencies
Local HP PA-RISC monitor contracts dominate: PDC/IODC calls, `hppa-defs.h`, IVA/vector setup, linker symbols, and HP tool commands in the makefile.

## Integration Points
Integrated by the hp74x makefile into `crt0.o`, `hppa.o`, boot/test images, and the remote debugger path used by PA-RISC target firmware. Consumers include sibling C/assembly files that need shared constants to match the monitor ABI.

## Risks
Main risk is semantic drift from the target monitor ABI or from newlib expectations for return values and exported symbol names.

## Test/Build Signals
The hp74x makefile has `test`, `checksum`, and `boot` targets that link `test`, produce a raw image, and manipulate an HP LIF volume.
