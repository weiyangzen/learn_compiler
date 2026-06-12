# Research: sources/valgrind/cachegrind/tests/test.c

## Purpose
This tiny C file is source input for Cachegrind annotation tests, not a compiled test program in this directory.

## Important APIs/Data Structures
The only API is `int main(void)`, with local variables `z` and `i`.

## Control Flow
`main` accumulates one million loop iterations into `z` and returns `z % 256`, giving the annotator a predictable loop body and return line.

## Dependencies
There are no headers or libraries. It is distributed as fixture source via `EXTRA_DIST`.

## Integration Points
The makefile comment identifies `test.c` as input for `cg_annotate` tests. `.cgout` and expected annotation files reference its source lines.

## Risks
Source formatting is part of the fixture. Editing the loop layout can alter line attribution in expected annotation output.

## Test/Build Signals
No build target exists. Passing annotation tests using this source are the signal.
