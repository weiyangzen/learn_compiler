# Research: sources/valgrind/memcheck/tests/riscv64-linux/scalar.c

## Purpose
`sources/valgrind/memcheck/tests/riscv64-linux/scalar.c` is a focused Valgrind Memcheck test artifact for RISC-V raw syscall scalar-argument definedness test. It belongs to the listed subset and should be understood as regression coverage rather than reusable application code.

## Important APIs/Data Structures
The important local interfaces and data structures are `GO`, `SY`, `FAIL`, `SUCC`, `FAILx`, raw `syscall`, `res`, and undefined scalar `x0`. These names define the test surface that Memcheck, the compiler, or the platform ABI must preserve for the expected diagnostics to remain meaningful.

## Control Flow
The control flow loads `x0` from uninitialised heap storage and runs selected syscalls with undefined scalar or pointer arguments, asserting expected success or failure. The file keeps the scenario compact so that a failure usually points at the relevant Memcheck wrapper, instruction semantic, signal path, or build rule.

## Dependencies
The file depends on riscv64-linux headers and ABI details, raw syscall numbers, inline RISC-V assembly where present, Valgrind headers, and Memcheck's expected-output filtering for this architecture.

## Integration Points
The integration point is Memcheck's riscv64-linux syscall or signal-context handling, including propagation of undefined values through architectural registers and kernel-visible frames.

## Risks
Risk is ABI coupling to riscv64-linux register, signal, and syscall layouts. Running outside Valgrind or on a kernel/libc with different context fields can hide or change the intended diagnostics.

## Test/Build Signals
Useful signals are successful riscv64 compilation, clean assertion behavior, deterministic filtered Memcheck stderr, and no loss of undefined-value origins across the tested syscall or signal path.
