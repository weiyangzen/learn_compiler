# Research: sources/valgrind/memcheck/tests/origin2-not-quite.c

## Purpose
Documents origin-tracking cases that older piggybacking approaches handled poorly but instrumentation-based tracking can improve.

## Important APIs/data structures
Uses noinline functions `t1`, `t2`, `t3`, heap-allocated uninitialized `double` and `float`, uninitialized stack `int`, and global `x`.

## Control flow
`main` asserts basic type sizes, calls three noinline tests, and returns the accumulated low byte. Each helper prints a label and uses an undefined value in a floating-point or integer conditional.

## Dependencies
Depends on GNU `noinline` attributes and standard allocator APIs.

## Integration points
Targets Memcheck origin tracking through floating-point values and stack values modified before use.

## Risks
Floating-point undefined values and compiler optimization can vary in generated code. Allocations are intentionally not freed.

## Test/build signals
Memcheck should produce uninitialized conditional diagnostics, with origin detail quality being the key expected-output dimension.
