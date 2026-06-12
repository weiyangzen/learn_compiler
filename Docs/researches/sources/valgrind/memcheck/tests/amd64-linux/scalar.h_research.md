# Research: sources/valgrind/memcheck/tests/amd64-linux/scalar.h

## Purpose
Helper header for amd64 Linux syscall scalar tests, parallel to the arm64 variant but using x86/Linux syscall numbers.

## Important APIs/Data Structures
Includes `vki-scnums-x86-linux.h` and headers for errno, fcntl, ptrace, stat, and mmap. Defines `GO`, `SY`, `FAIL`, `SUCC`, `SUCC_OR_FAIL`, `FAILx`, and `SUCC_OR_FAILx`.

## Control Flow
Provides only macros/declarations. `GO` prints section banners; `SY` assigns `res = syscall`; failure macros assert return values or errno.

## Dependencies
Depends on Valgrind kernel-interface syscall definitions and a manual `syscall` declaration.

## Integration Points
Included by `amd64-linux/scalar.c` for concise syscall test cases.

## Risks
Expected errno differences or syscall-number header mismatches break assertions. The macros print to stderr, so filters must keep line formats stable.

## Test/Build Signals
Build signal is successful inclusion in `scalar`; runtime signal is assertion-guided matching of `scalar.stderr.exp`.
