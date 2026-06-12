# Research: sources/valgrind/memcheck/tests/amd64-linux/scalar.c

## Purpose
Compact amd64 Linux syscall scalar-argument test covering representative syscalls and resource-limit wrappers.

## Important APIs/Data Structures
Uses `scalar.h`, `../../memcheck.h`, `malloc`-derived uninitialized `x0`, return variable `res`, and syscall constants such as `__NR_read`, `__NR_write`, `__NR_getrlimit`, `__NR_setrlimit`, `__NR_waitid`, `__NR_prlimit64`, and `__NR_exit`.

## Control Flow
Main creates an undefined zero-like scalar, emits `GO` headers, calls syscalls with undefined or invalid arguments, validates expected failures/successes, tests an invalid syscall number, and finally calls `exit` with undefined status before an unreachable assertion.

## Dependencies
Depends on amd64/Linux syscall ABI, libc `syscall`, resource-limit constants, and Memcheck syscall pre-wrapper diagnostics.

## Integration Points
Built by `amd64-linux/Makefile.am` and filtered through `filter_scalar`/`filter_stderr`.

## Risks
The final `__NR_exit` terminates the process path intentionally; edits must preserve test ordering. Kernel errno behavior for `prlimit64` and `waitid` can affect expectations.

## Test/Build Signals
Passing signal is expected stderr diagnostics and no assertion failure before the intentional exit path.
