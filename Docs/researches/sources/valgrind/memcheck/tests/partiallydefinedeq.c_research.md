# Research: sources/valgrind/memcheck/tests/partiallydefinedeq.c

## Purpose

`partiallydefinedeq.c` exercises Memcheck's expensive equality/inequality definedness logic for partially defined integers. It checks that comparisons whose result is determined by defined bytes do not produce false undefined-condition errors.

## Important APIs and Data Structures

The central function is noinline `foo(int *p1, int *p2, unsigned int *hack)`, which writes the literal `0x80808080` through `hack` and compares `*p1 == *p2`. `main` allocates two `int` objects, accesses their low halves through `short *`, and calls `foo` in three definedness states.

## Control Flow

The first call compares two completely undefined words and should report an error. The second defines halfwords to different values, making inequality knowable without reading undefined halves. The third defines equal halfwords, so equality depends on the undefined halves and should report again.

## Dependencies

It depends on `stdio` and `stdlib`. The behavior also depends on compiler and target instruction selection because the literal write is a trigger for Memcheck's special comparison handling.

## Integration Points

The file integrates with Memcheck's V-bit propagation for integer comparison primitives. It includes target notes for ppc, ARM, and s390x because their compare lowering can produce different numbers of errors.

## Risks

Optimization, constant-pool placement, or architecture compare primops can change whether the expensive scheme is used. The intentionally undefined allocated words must not be initialized by refactoring.

## Test and Build Signals

Expected signals are two or three undefined-condition diagnostics depending on target, plus `foo`/`bar` stdout that confirms the comparison paths executed.
