# Research: sources/valgrind/memcheck/tests/wrap5.c

## Purpose

`wrap5.c` extends nested wrapper recursion with heap allocation activity. It checks that wrapped user functions and Memcheck's malloc/free interception can coexist without corrupting redirection state.

## Important APIs/Data Structures

The file defines `Lard` list nodes, global `lard`, and counter `ctr`. `addMoreLard()` periodically allocates nodes. Wrappers for `fact1()` and `fact2()` use `OrigFn`, `VALGRIND_GET_ORIG_FN()`, and `CALL_FN_W_W()`.

## Control Flow

`fact1()` and `fact2()` call `addMoreLard()` during recursion. Their wrappers also allocate before and after original calls; `fact1` wrapper additionally calls `fact2(2)` for larger `n`. `main()` computes `fact1(7)`, reports allocation count, and frees the linked list.

## Dependencies

It depends on `valgrind.h`, standard I/O, and heap allocation APIs. Memcheck's allocator interception is part of the tested environment.

## Integration Points

The test combines function wrapping with allocator wrappers/replacements, complementing `wrap4.c` and the malloc-specific tests.

## Risks

Expected allocation counts are tied to recursion depth and wrapper behavior. Memory leaks would obscure wrapper failures, so `main()` frees the list. Native and Valgrind results differ because wrappers change control flow.

## Test/Build Signals

Success is the expected wrapped trace, deterministic modified factorial result for `fact1(7)`, reported `Lard` allocation count, and no unexpected Memcheck allocation errors.
