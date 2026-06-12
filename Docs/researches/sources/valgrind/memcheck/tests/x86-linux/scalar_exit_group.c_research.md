# Research: sources/valgrind/memcheck/tests/x86-linux/scalar_exit_group.c

## Purpose
This small test isolates `__NR_exit_group`, a syscall that terminates the process and therefore cannot be exercised inside the main scalar harness.

## Important APIs and Data Structures
It includes `scalar.h`, uses `malloc` to create an uninitialised `long`, derives `x0`, and calls raw syscall number `__NR_exit_group` through `SY`. The only expected diagnostic is `1s 0m`: one undefined scalar argument and no memory argument.

## Control Flow
`main` allocates, reads `x0`, prints the `GO` header for syscall 252, invokes `exit_group(x0)`, and does not run any result assertion because the syscall should end the process. A `return 0` exists only as syntactic fallback.

## Dependencies
It depends on `scalar.h` for syscall constants/macros and on Linux x86 `exit_group` semantics.

## Integration Points
This complements `scalar.c`, which marks `__NR_exit_group` as tested elsewhere. The Valgrind test suite uses this separate executable to observe the Memcheck argument-definedness report before process exit.

## Risks
If the syscall fails unexpectedly, the function could return and make the fallback path relevant. Undefined argument generation depends on compiler preserving the uninitialised heap read used throughout the scalar tests.

## Test/Build Signals
A good run prints the `__NR_exit_group` header, produces the expected undefined scalar diagnostic, and exits through the syscall without assertion output.
