# Research: sources/valgrind/none/tests/amd64-solaris/syscall_return_args.c

## Purpose
Verifies that Valgrind correctly handles Solaris AMD64 syscalls returning either one value in `%rax` or two values in `%rdx:%rax`.

## Important APIs/Data Structures
Uses `SYS_lwp_self`, `SYS_getpid`, inline `syscall`, and `uint64_t` result slots. `GARBAGE` seeds `%rdx` and result variables to detect whether Valgrind preserves or updates high/low return registers appropriately.

## Control Flow
`syscall_rval` loads a syscall number into `%rax`, garbage into `%rdx`, executes `syscall`, then stores `%rdx` and `%rax` through caller-provided pointers. `syscall_rval1` expects `lwp_self` to leave the high result as garbage and low result as `1`. `syscall_rval2` expects `getpid` to set both values. `main` ORs both checks and prints `FAIL` on error.

## Dependencies
Depends on Solaris AMD64 syscall ABI, system call numbers from `<sys/syscall.h>`, inline assembly constraints, and Valgrind syscall-wrapper semantics.

## Integration Points
Built by `amd64-solaris/Makefile.am` and run via `syscall_return_args.vgtest`.

## Risks
The test encodes expected `lwp_self` low return as `1`, which assumes the test's LWP id. Kernel ABI or thread setup changes could alter the expectation.

## Test/Build Signals
Success exits zero with no `FAIL`. Failure prints either `rval1 FAILED` or `rval2 FAILED` with the observed high/low register values.
