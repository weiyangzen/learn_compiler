# Research: sources/newlib-cygwin/newlib/testsuite/newlib.string/memmove1.c

## Purpose
This test validates `memmove` behavior for zero through 63 bytes across non-overlapping, source-before-destination overlap, and source-after-destination overlap cases. It is designed to catch direction errors in optimized memmove routines.

## Important APIs/Data Structures
`MAX` controls the tested size range. `mymemmove` is a simple reference implementation. `xmemmove` wraps the real `memmove` and checks that it returns the destination pointer; it is marked `__noinline__` to reduce compiler builtin substitution. `fill` initializes test arrays with deterministic positional data.

## Control Flow
`main` performs three sweeps. The non-overlap loop compares `memmove` against `mymemmove` on separate source/destination arrays. The overlap-from-before loop varies source positions before destination. The overlap-from-after loop varies source positions after destination. Each comparison uses `memcmp` over the full guarded array and aborts if any error was recorded.

## Dependencies
The file depends on `<string.h>`, `<stdio.h>`, `<stdlib.h>`, and compiler support for the GNU `__noinline__` attribute.

## Integration Points
It runs as a normal testsuite executable. Because it compares the entire guard-filled array, it detects both wrong copied content and writes outside the intended range.

## Risks
There is a global `errors` and a local `int errors = 0` in `main`; `xmemmove` increments the global while the final abort checks the local, so wrong return values may be reported but not cause failure unless a content mismatch also occurs. The tested maximum is intentionally modest for simulator speed.

## Test/Build Signals
Success exits zero. Content mismatches print a bounded diagnostic and cause abort; return-pointer-only failures may only appear in stdout because of the shadowed `errors` variable.
