# Research: sources/valgrind/none/tests/linux/membarrier.c

## Purpose
This file probes the Linux `membarrier` syscall through Valgrind. It performs a query operation and reports completion, checking that the syscall wrapper recognizes or safely forwards the call.

## Important APIs/data structures
The test uses `syscall(__NR_membarrier, 0)` where argument 0 is documented inline as a query. It writes `Done.` to stderr with `fprintf()`.

## Control flow
`main()` calls the raw syscall and ignores its return value. It then prints `Done.` and exits 0.

## Dependencies
The source depends on Linux syscall numbering via `<linux/unistd.h>` and libc's `syscall()` declaration from `<unistd.h>`. It does not require a higher-level membarrier wrapper.

## Integration points
The integration target is Valgrind's raw syscall dispatch for `__NR_membarrier`. The file tests that an unsupported, supported, or kernel-denied result does not destabilize execution.

## Risks
The syscall may be unavailable or return an error on some kernels, but this source treats that as acceptable by ignoring the return. Therefore the main failure signal is wrapper instability, not syscall success.

## Test/build signals
Build requires `__NR_membarrier` to be defined by Linux headers. Runtime success is the stderr line `Done.` and normal termination.
