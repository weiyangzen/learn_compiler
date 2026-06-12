# Research: sources/valgrind/memcheck/tests/x86-linux/scalar.c

## Purpose
This is the main x86 Linux Memcheck scalar syscall regression harness. It intentionally passes undefined scalar values and invalid pointer values to a large sweep of x86 syscall numbers so Valgrind can report argument definedness (`s`) and memory-addressability (`m`) diagnostics without the test needing meaningful syscall success.

## Important APIs and Data Structures
The file uses raw `syscall()` through the `SY` macro from `scalar.h`, x86 `__NR_*` numbers from Valgrind's vki headers, and Memcheck client requests from `../../memcheck.h`. Its main test value is `x0`, loaded from uninitialised heap memory but expected to be numerically zero. Environment probes for Docker and WSL adjust assertions for syscalls with platform-dependent behavior.

## Control Flow
`main` allocates one long, derives `x0`, detects Docker/WSL, then runs a long sequence of `GO`, `SY`, and `FAIL`/`SUCC` checks. Each block targets one syscall or variant, records the expected scalar/memory-error count in stderr, invokes the syscall with crafted arguments, and asserts only broad success/failure or a specific errno where stable.

## Dependencies
It depends on `scalar.h`, Valgrind Memcheck client headers, Linux syscall constants, libc `syscall`, and x86 Linux syscall numbering. It also depends on kernel/container behavior for syscalls such as uid/gid and nice.

## Integration Points
The companion `.vgtest` and expected stderr files in the Valgrind test suite consume the printed `GO` labels and Memcheck diagnostics. Terminating or forking syscalls are split into separate files so this broad harness can continue running.

## Risks
The test is fragile against kernel ABI changes, unimplemented wrappers, WSL behavior, Docker capability restrictions, and Memcheck error coalescing. Because it intentionally uses undefined values, compiler optimization or sanitizers could alter the intended behavior if build flags change.

## Test/Build Signals
A passing run reaches the end without assertion failure and emits the expected syscall section headers plus Memcheck scalar/memory diagnostics. Build signals include successful 32-bit x86 compilation with warnings about uninitialised values suppressed by the test make rules.
