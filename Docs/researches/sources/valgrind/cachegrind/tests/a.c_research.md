# Research: sources/valgrind/cachegrind/tests/a.c

## Purpose
This is a tiny C source fixture used by Cachegrind annotation tests rather than compiled by the local `Makefile.am`. It gives `cg_annotate` a predictable source file with a short loop and return expression.

## Important APIs/Data Structures
The only API is `int main(void)`. Local variables are `z` and loop index `i`; there are no external data structures.

## Control Flow
`main` initializes `z`, runs a `for` loop from `0` to `999999`, adds each index to `z`, and returns `z % 256`. The loop creates source lines with measurable instruction attribution.

## Dependencies
There are no headers or libraries. The file depends only on standard C syntax and is included in `EXTRA_DIST` by the Cachegrind tests makefile.

## Integration Points
The makefile comment says `a.c` is input for `cg_annotate` tests such as `ann1a` and `ann1b`. Expected `.post.exp` and `.stderr.exp` files compare the annotation output.

## Risks
Optimizing compilers could transform this loop if it were built, but the test harness uses it as source text for annotation. Editing line count or statement layout would change expected annotation positions.

## Test/Build Signals
The file is not a `check_PROGRAMS` target. Passing annotation tests indicate that Cachegrind can map counters onto this source layout.
