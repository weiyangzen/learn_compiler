# Research: sources/valgrind/none/tests/amd64/xadd.c

## Purpose
This test validates the rare register-to-register `xadd` form on x86/amd64. It is a small arithmetic and decode regression rather than a concurrency test.

## Important APIs/Data Structures
The `XADD_R_R(_addr,_lval)` macro emits `xadd %1, %0` with register operands and uses tied input/output constraints. Platform macros select x86 or amd64 builds based on compiler predefined architecture macros.

## Control Flow
`main()` initializes `d = 20` and `s = 2`, executes `XADD_R_R(s, d)`, computes `s + d`, asserts that the result is `42`, prints `success` or `failure`, and returns the computed value.

## Dependencies
The file includes `config.h`, `<stdio.h>`, and `<assert.h>`. It supports only `__i386__` and `__x86_64__`; other architectures hit a preprocessor error.

## Integration Points
The amd64 makefile distributes `xadd.stdout.exp` and `xadd.vgtest`, and builds `xadd` as a check program.

## Risks
The function returns `42` on success rather than zero, so harness expectations must account for the `.vgtest` behavior. The `"flags"` clobber spelling relies on compiler support. The macro name `_addr` is misleading because both operands are registers.

## Test/Build Signals
The visible success signal is stdout `success` plus the assertion not firing. A wrong exchange/add implementation changes the sum or triggers the assertion.
