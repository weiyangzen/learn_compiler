# Research: sources/valgrind/memcheck/tests/x86-linux/scalar_vfork.c

## Purpose
This companion isolates raw `vfork` syscall testing for x86 Linux. It avoids putting a process-control syscall with unusual parent/child semantics inside the broad scalar harness.

## Important APIs and Data Structures
It includes `scalar.h`, declares an unused `res`, and invokes `SY(__NR_vfork)` with no arguments. The expected label is `0e`, indicating no argument errors.

## Control Flow
`main` prints the `__NR_vfork` header, invokes the syscall, and returns. The comment notes Valgrind routes it through fork-style handling rather than directly using `sys_vfork`.

## Dependencies
It depends on x86 Linux syscall number 190 and Valgrind's syscall wrapper behavior for vfork.

## Integration Points
The main scalar file marks `vfork` as delegated. The separate executable lets the test harness observe tool stability around vfork without contaminating the main syscall sequence.

## Risks
`vfork` is sensitive to runtime and tool implementation details. Since no result is asserted, only abnormal termination or unexpected diagnostics reveal regressions.

## Test/Build Signals
Passing behavior is clean execution with the `__NR_vfork` section header and no scalar or memory argument complaints.
