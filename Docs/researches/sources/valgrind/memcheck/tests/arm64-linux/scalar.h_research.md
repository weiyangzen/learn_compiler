# Research: sources/valgrind/memcheck/tests/arm64-linux/scalar.h

## Purpose
This header provides syscall numbering, declarations, and assertion helpers for the arm64 Linux scalar syscall Memcheck test.

## Important APIs/Data Structures
It includes `vki-scnums-arm64-linux.h`, declares `extern long int syscall(long int, ...)`, and defines `GO`, `SY`, `FAIL`, `SUCC`, `SUCC_OR_FAIL`, `FAILx`, and `SUCC_OR_FAILx`.

## Control Flow
`GO` prints formatted case headers; `SY` assigns syscall results to caller-local `res`; outcome macros assert or validate `errno`, printing diagnostics and exiting on mismatch.

## Dependencies
The header depends on Valgrind's arm64 syscall-number header and standard headers for `errno`, file flags, ptrace, mmap, stat, and C library utilities. It avoids `<unistd.h>` because of the vki include.

## Integration Points
Included by `arm64-linux/scalar.c`. Its output formatting determines expected stderr structure.

## Risks
Macros assume a local variable named `res`. The manual syscall declaration must remain compatible with libc.

## Test/Build Signals
Successful compilation of `scalar.c` and clear mismatch diagnostics from `FAILx`/`SUCC_OR_FAILx` show the helper contract is working.
