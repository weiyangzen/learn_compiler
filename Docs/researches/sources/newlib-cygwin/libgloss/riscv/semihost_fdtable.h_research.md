# Research: sources/newlib-cygwin/libgloss/riscv/semihost_fdtable.h

## Purpose
Declares the RISC-V semihosting descriptor table interface.

## Important APIs/Data Structures
Defines `struct fdentry { int handle; }` and declares `init_semihosting`, `__add_fdentry`, `__get_fdentry`, and `__remove_fdentry`.

## Control Flow
No implementation flow is present; semihost open/close/read/write wrappers call these functions to translate newlib descriptors to host handles.

## Dependencies
Depends on `semihost-sys_fdtable.c` for storage and behavior.

## Integration Points
Included by semihosting syscall wrappers in `libsemihost.a`.

## Risks
The API exposes raw table entries, so callers must handle `NULL` and avoid using removed descriptors.

## Test/Build Signals
Open/close/read/write semihost tests that reuse descriptors validate this interface.
