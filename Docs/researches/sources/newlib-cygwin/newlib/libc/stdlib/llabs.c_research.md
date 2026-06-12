# Research: sources/newlib-cygwin/newlib/libc/stdlib/llabs.c

## Purpose

`llabs.c` implements the C99 `llabs()` absolute-value helper for `long long`.

## Important APIs/Data Structures

- `llabs(long long j)` returns the absolute value as `long long`.
- The function is the `long long` width companion to `abs`, `labs`, and `imaxabs`.

## Control Flow

The function tests the sign and returns either the original value or its negation. It is a pure leaf routine with no heap use, reentrancy state, errno updates, or locale behavior; the only observable result is the returned integer value.

## Dependencies

`stdlib.h` provides the declaration.

## Integration Points

This is the `long long` member of the standard absolute-value family. It is used by C99 callers that need a fixed minimum width larger than `long` on some ABIs, and it should remain behaviorally aligned with the other absolute-value files in this directory.

## Risks

- The most negative `long long` has no positive representation, so the standard signed-overflow boundary applies.
- Changing the implementation to special-case that boundary would create behavior inconsistent with the simple C operator semantics used by sibling helpers.

## Test/Build Signals

Tests should cover zero, positive, negative, `LLONG_MAX`, and target/compiler behavior around `LLONG_MIN`. Build signals should include C99-capable configurations where `long long` and `llabs` are exposed by `<stdlib.h>`.
