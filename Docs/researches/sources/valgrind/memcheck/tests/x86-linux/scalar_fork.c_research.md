# Research: sources/valgrind/memcheck/tests/x86-linux/scalar_fork.c

## Purpose
This file isolates testing of raw x86 Linux `fork` syscall handling, avoiding the main scalar sweep's single-process assumptions.

## Important APIs and Data Structures
It includes `scalar.h`, declares an unused `res`, and uses `GO(__NR_fork, "0e")` followed by `SY(__NR_fork)`. There are no user data structures or syscall arguments.

## Control Flow
`main` prints the test header, invokes `fork`, and returns. Both parent and child can continue to `return 0`, so the test relies on the harness to tolerate the process split.

## Dependencies
The file depends on raw x86 syscall constants and libc `syscall` through `scalar.h`. It also depends on Valgrind's fork wrapper behavior.

## Integration Points
`scalar.c` marks `__NR_fork` as handled by this companion. The expected result is not a scalar or memory-argument error but correct tool behavior around process creation.

## Risks
Fork behavior under Valgrind, containers, and test harness process accounting can be sensitive. No assertion checks the return value, so failures are primarily detected by abnormal process behavior or unexpected Valgrind output.

## Test/Build Signals
Successful execution prints the fork header and terminates cleanly in both parent and child, with no Memcheck argument errors expected.
