# Research: sources/newlib-cygwin/libgloss/hp74x/iva_table.h

## Purpose
Defines the HP PA-RISC interruption-vector table layout and vector-slot constants used by vector assembly. HP PA-RISC HP 9000/74x libgloss board-support and monitor-debugger code for booting, console I/O, exception vectors, and GDB remote-stub behavior.

## Important APIs/Data Structures
Key macros/constants: `cstring`, `cstringz`, `R_sr0`, `R_sr1`, `R_sr2`, `R_sr3`, `R_sr4`, `R_sr5`, `R_sr6`, `R_sr7`, `R_gr0`, `R_gr1`, `R_gr2`, `R_gr3`, `R_gr4`, `R_gr5`.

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
