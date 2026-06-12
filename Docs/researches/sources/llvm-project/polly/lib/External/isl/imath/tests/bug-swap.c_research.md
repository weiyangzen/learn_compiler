# Research: sources/llvm-project/polly/lib/External/isl/imath/tests/bug-swap.c

## Purpose
`tests/bug-swap.c` is a focused regression test for `mp_int_swap` when both values are stored in their embedded `single` fields.

## Important APIs and Data Structures
The test uses two `mpz_t` values, initializes them with `mp_int_init_value`, swaps them with `mp_int_swap`, inspects `digits` pointer identity against each object's own `single` field, and clears both values.

## Control Flow
`main` initializes `a = 1` and `b = 16`, swaps them, checks that both digit pointers still point to their respective embedded storage and that the values were exchanged, prints `OK` or `FAILED`, clears values, and returns failure status on mismatch.

## Dependencies
It includes stdio and `imath.h`.

## Integration Points
This test targets the pointer-fixup branch in `mp_int_swap` from `imath.c`, which corrects embedded digit pointers after structure swapping.

## Risks
The test is intentionally narrow: it does not cover heap-backed values, mixed embedded/heap values, or self-swap. It directly inspects representation internals from the public struct, so it is tied to the current ABI.

## Test and Build Signals
Build requires `imath.c`. Runtime success is `REGRESSION: mp_int_swap() on self-stored values: OK` and process exit code zero.
