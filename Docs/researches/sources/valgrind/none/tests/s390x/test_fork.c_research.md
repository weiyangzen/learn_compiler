# Research: sources/valgrind/none/tests/s390x/test_fork.c

## Purpose
Tests direct syscall execution for `fork`, `wait4`, `write`, and `exit` through the s390x `svc` wrappers rather than libc.

## Important APIs/Data Structures
Uses `svc0(__NR_fork)` to fork, `SAY()` from `test.h` for child/parent/error output, `svc4(__NR_wait4, ...)` in the parent, and `EXIT(0)` to terminate via syscall.

## Control Flow
`main()` switches on the fork return: child prints `child`, error prints `error`, parent waits and prints `parent`, then all paths call `EXIT(0)`.

## Dependencies
Depends on `<asm/unistd.h>` and local `test.h`/`svc.h`. Requires Linux s390x syscall ABI support.

## Integration Points
Integrates with syscall and process-control regression coverage for Valgrind on s390x.

## Risks
Fork ordering and output interleaving are controlled by parent wait but still depend on syscall correctness. The direct syscall path avoids libc cleanup, so resource handling is intentionally minimal.

## Test/Build Signals
Passing output should show child then parent, with no error line. Build success confirms syscall number headers and s390x inline assembly support.
