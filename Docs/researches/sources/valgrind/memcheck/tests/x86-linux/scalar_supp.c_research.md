# Research: sources/valgrind/memcheck/tests/x86-linux/scalar_supp.c

## Purpose
This is a compact support test for syscall suppression behavior. It deliberately creates multiple Memcheck complaints around a single `write` syscall so suppression matching can be validated.

## Important APIs and Data Structures
The file uses libc `syscall`, `__NR_write`, an uninitialised `int` from `pi[0]`, and an uninitialised `char *` from `pc[0]`. No Valgrind macros are included directly; the behavior is driven by Memcheck observing the raw syscall.

## Control Flow
`main` allocates an `int` and a `char *`, then calls `syscall(pi[0] + __NR_write, pi[0], pc[0], pi[0] + 1)`. This makes the syscall number, file descriptor, buffer pointer, and count undefined, and points the buffer at unaddressable memory.

## Dependencies
It depends on Linux syscall numbering, libc `syscall`, and Memcheck's syscall argument checker.

## Integration Points
This file is used by suppression-related tests rather than the main scalar enumeration. Its predictable cluster of five errors is useful for checking suppression files and stderr normalization.

## Risks
The comment assumes the uninitialised values are numerically zero, matching allocator behavior under Memcheck's definedness model. Compiler optimization could disturb the intended uninitialised reads if flags change.

## Test/Build Signals
A useful run emits five Memcheck errors around the `write` syscall and exits normally. There is no internal assertion.
