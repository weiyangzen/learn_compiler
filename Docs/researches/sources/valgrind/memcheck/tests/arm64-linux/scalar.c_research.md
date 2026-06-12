# Research: sources/valgrind/memcheck/tests/arm64-linux/scalar.c

## Purpose
This large arm64 Linux test deliberately exercises Memcheck's syscall scalar and memory argument checking across many Linux syscalls, ordered roughly by x86 syscall-number history to ease expected-output comparison.

## Important APIs/Data Structures
It uses `VALGRIND_MAKE_MEM_NOACCESS`, helper macros from `scalar.h`, an undefined heap-derived `x0`, and many `__NR_*` constants from the arm64 vki syscall header. Special local structures cover cases such as `sigaltstack` and `io_destroy`.

## Control Flow
`main` initializes `x0`, then logs and invokes many syscall cases with undefined scalar arguments, invalid pointers, or carefully constructed edge inputs. Each case asserts failure, success, optional success/failure, or a specific errno. Unsupported or unhandled syscalls are documented and often logged as `n/a` without invocation. The final `__NR_exit` should terminate, with `assert(0)` as a guard.

## Dependencies
It depends on `../../memcheck.h`, `scalar.h`, Linux headers for scheduling, signals, mmap, ioctls, clone/futex constants, and direct `syscall`. It is arm64-specific even though comments reference x86 ordering.

## Integration Points
Built by `arm64-linux/Makefile.am` as `scalar` and compared to `scalar.stderr.exp`. It is one of the broadest syscall-wrapper coverage points in this subset.

## Risks
Kernel versions, permissions, and wrapper coverage affect return values. Many invalid pointers are chosen to trigger Memcheck reports without crashing Valgrind's pre-syscall wrappers, so edits require care.

## Test/Build Signals
Expected stderr contains case headers plus Memcheck scalar/memory diagnostics. Assertion failures identify syscall result or errno drift.
