# Research: sources/newlib-cygwin/libgloss/i960/asm.h

## Purpose
i960 assembly helper header defining a consistent `ENTRY` macro. Intel i960 mon960 runtime support: crt0 registration, simulator/monitor syscall veneers, and simple libc glue.

## Important APIs/Data Structures
Key macros/constants: `ASM_H`, `_C_LABEL`, `_ASM_LABEL`, `_ENTRY`, `ENTRY`.

## Control Flow
Control flow follows the local target-support role: setup functions initialize state or metadata, service functions translate newlib calls into target monitor operations, and helper routines return simple status values to the caller.

## Dependencies
Depends on mon960 syscall numbers, `asm.h` entry macros, monitor `calls` conventions, and linker-provided heap end symbols.

## Integration Points
Built by `i960/Makefile.inc` into `crt0.o`, `mon960.ld`, and `libmon960.a` for i960 monitor/simulator targets. Consumers include sibling C/assembly files that need shared constants to match the monitor ABI.

## Risks
Main risk is semantic drift from the target monitor ABI or from newlib expectations for return values and exported symbol names.

## Test/Build Signals
The i960 build should produce `crt0.o` and `libmon960.a`; monitor smoke tests are read/write/open/close/lseek calls through mon960 veneers.
