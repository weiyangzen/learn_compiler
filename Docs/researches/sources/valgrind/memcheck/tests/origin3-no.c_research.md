# Research: sources/valgrind/memcheck/tests/origin3-no.c

## Purpose
Exercises difficult origin-tracking cases involving small, unaligned, and partially marked undefined values.

## Important APIs/data structures
Uses noinline helpers `t1` through `t6`, `malloc`, `calloc`, `VALGRIND_MAKE_MEM_UNDEFINED`, and global accumulator `x`.

## Control flow
`main` calls six helpers. They test 8-bit heap undefined values, 8-bit slices from 32-bit stack undefined values, normal 32-bit heap undefined values, unaligned 32-bit reads, modified undefined values, and three partially undefined integers created through overlapping unaligned `MAKE_MEM_UNDEFINED` calls.

## Dependencies
Depends on Memcheck client requests and GNU noinline attributes.

## Integration points
Targets edge cases in Memcheck origin tags, especially when undefinedness does not align with native word boundaries.

## Risks
Some comments describe limitations of older algorithms; expected origin attribution may intentionally be absent or partial for certain cases.

## Test/build signals
Memcheck should report uninitialized conditionals for the cases; the expected files likely distinguish which diagnostics have useful origin information.
