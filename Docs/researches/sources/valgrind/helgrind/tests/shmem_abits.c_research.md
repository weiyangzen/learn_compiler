# Research: sources/valgrind/helgrind/tests/shmem_abits.c

## Purpose
This test validates Helgrind's `VALGRIND_HG_GET_ABITS` client request for querying addressability bits across heap, code, and stack memory.

## Important APIs/Data Structures
`shadow[MAX]` stores returned addressability bytes. Macros `V` and `CHK` drive assertions. `check()` compares returned counts and per-byte access values, including heap redzone checks. `popped_stack_address()` creates and returns a stack address for post-return probing.

## Control Flow
`main()` checks an allocated heap block before and after free, checks bytes of function code, checks a stack address, then allocates many heap blocks around 8 KB SecMap boundaries and randomly frees/checks them. The use-after-return check is compiled out, but `popped_stack_address()` is still called.

## Dependencies
It depends on Valgrind `helgrind.h`, malloc/free, stdio, assertions, string copying, and random numbers.

## Integration Points
This file directly exercises a Helgrind client request rather than only pthread intercepts. It is important for shadow-memory addressability tracking around heap redzones and SecMap boundaries.

## Risks
The test assumes heap redzone behavior and SecMap sizing comments that may change with Helgrind internals. Random freeing is not seeded, so it is deterministic for a given libc but still covers varied indices.

## Test/Build Signals
Expected stderr progress headings appear, and verification failures print explicit line-number diagnostics. A passing run has no such failures.
