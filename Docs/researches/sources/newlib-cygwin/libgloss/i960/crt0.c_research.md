# Research: sources/newlib-cygwin/libgloss/i960/crt0.c

## Purpose
i960 constructor/destructor support file that wires init/fini arrays into startup/exit behavior. Intel i960 mon960 runtime support: crt0 registration, simulator/monitor syscall veneers, and simple libc glue.

## Important APIs/Data Structures
Primary functions/entry labels: `enable_tracing`, `set_stack`, `init_Cregs`, `_start`. Local macros/constants: `ENABLE_TRACE_MASK`, `STACK_ALIGN`.

## Control Flow
Control flow follows the local target-support role: setup functions initialize state or metadata, service functions translate newlib calls into target monitor operations, and helper routines return simple status values to the caller.

## Dependencies
Depends on mon960 syscall numbers, `asm.h` entry macros, monitor `calls` conventions, and linker-provided heap end symbols.

## Integration Points
Built by `i960/Makefile.inc` into `crt0.o`, `mon960.ld`, and `libmon960.a` for i960 monitor/simulator targets.

## Risks
Heap pointers rely on linker symbols and have limited collision checking, so linker-script or memory-map changes are risky.

## Test/Build Signals
The i960 build should produce `crt0.o` and `libmon960.a`; monitor smoke tests are read/write/open/close/lseek calls through mon960 veneers.
