# Research: sources/newlib-cygwin/libgloss/i960/mon-read.c

## Purpose
i960 read wrapper that delegates to the mon960 `_sys_read` veneer and propagates monitor errors. Intel i960 mon960 runtime support: crt0 registration, simulator/monitor syscall veneers, and simple libc glue.

## Important APIs/Data Structures
Primary functions/entry labels: `read`. Includes: `errno.h`.

## Control Flow
Control flow follows the local target-support role: setup functions initialize state or metadata, service functions translate newlib calls into target monitor operations, and helper routines return simple status values to the caller.

## Dependencies
Depends on mon960 syscall numbers, `asm.h` entry macros, monitor `calls` conventions, and linker-provided heap end symbols. Direct includes in this file are `errno.h`.

## Integration Points
Built by `i960/Makefile.inc` into `crt0.o`, `mon960.ld`, and `libmon960.a` for i960 monitor/simulator targets.

## Risks
Main risk is semantic drift from the target monitor ABI or from newlib expectations for return values and exported symbol names.

## Test/Build Signals
The i960 build should produce `crt0.o` and `libmon960.a`; monitor smoke tests are read/write/open/close/lseek calls through mon960 veneers.
