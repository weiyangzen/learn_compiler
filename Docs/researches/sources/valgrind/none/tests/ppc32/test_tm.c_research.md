# Research: sources/valgrind/none/tests/ppc32/test_tm.c

## Purpose

`test_tm.c` is a minimal hardware transactional memory smoke test. It checks that a transaction started with the compiler's HTM builtins can run under Valgrind and return the transactional path result.

## Important APIs and Data Structures

- Build guard: HTM logic is compiled only when `SUPPORTS_HTM` is defined.
- `htm_begin(int r3, int r4)` is marked `noinline` and wraps `__builtin_tbegin(0)` and `__builtin_tend(0)`.
- `main()` calls `htm_begin(10, 20)` and prints the observed and expected return value.

## Control Flow

When HTM is supported, `main()` calls `htm_begin()`. If `__builtin_tbegin(0)` succeeds, the function stores `r3`, ends the transaction with `__builtin_tend(0)`, and returns `10`; if the begin fails, it returns `r4`, which would print `20`. Without HTM support, the program prints `No HTM support.` and exits successfully.

## Dependencies

The file depends on compiler support for PPC HTM builtins and the `SUPPORTS_HTM` configure/build define. It otherwise only needs `<stdio.h>`.

## Integration Points

This is part of Valgrind's PPC32 `none` tests for transactional memory instruction recognition and behavior. The stdout line is intended for expected-output comparison, with the supported path expecting `ret = 10, expected = 10`.

## Risks

Transactional memory support depends on compiler, assembler, CPU, kernel, and Valgrind support. A runtime environment that aborts transactions can legitimately take the fallback path unless the expected-output setup accounts for it. The `noinline` attribute helps keep the generated HTM instruction sequence visible and stable.

## Test and Build Signals

Supported builds should compile HTM builtins and print `ret = 10, expected = 10`. Unsupported builds should compile the fallback branch and print `No HTM support.`.
