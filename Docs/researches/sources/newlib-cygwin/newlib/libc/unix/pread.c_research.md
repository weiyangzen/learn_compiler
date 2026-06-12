# Research: sources/newlib-cygwin/newlib/libc/unix/pread.c

## Purpose
Implements positioned read without changing the caller-visible file offset when possible.

## Important APIs/Data Structures
Exported/local functions or labels: `function`, `pread`. Key macros/constants: none detected. Data structures touched: `named structs`.

## Control Flow
The implementation enters through `function`, `pread` and composes lower-level libc/POSIX calls `read`, `lseek` to provide the higher-level Unix helper behavior.

## Dependencies
headers `<unistd.h>`, `<_ansi.h>`, `<unistd.h>`, `<reent.h>`; POSIX-like file, directory, terminal, or signal syscall layer.

## Integration Points
Integrated as optional Unix compatibility APIs layered over the target file, directory, terminal, and signal primitives.

## Risks
These helpers compose multiple syscalls, so partial failures, errno preservation, path length growth, descriptor lifetime, and concurrent filesystem changes are key risks.

## Test/Build Signals
Test signal: POSIX compatibility tests on paths, descriptors, terminal behavior, signals, or utmp/password fixtures depending on the API; also run target build to catch missing syscall hooks. Source footprint: 76 lines in the listed source file.
