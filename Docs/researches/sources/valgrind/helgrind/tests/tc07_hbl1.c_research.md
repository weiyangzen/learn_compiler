# Research: sources/valgrind/helgrind/tests/tc07_hbl1.c

## Purpose
This positive test verifies that Helgrind recognizes hardware atomic increment sequences as synchronization-safe rather than reporting races.

## Important APIs/Data Structures
Global `x` is incremented via architecture-specific `INC(_lval,_lqual)` macros using locked x86 instructions, LL/SC loops, compare-and-swap loops, or AMO instructions depending on platform macros.

## Control Flow
`main()` starts one child that calls `INC(x, ...)`, calls `INC(x, ...)` itself, joins the child, and prints `x`.

## Dependencies
The file depends on pthreads, stdio, stdlib, platform preprocessor detection, and inline assembly or compiler atomic support. `Makefile.am` adds ARM-specific `-mcpu=cortex-a8` when needed.

## Integration Points
It tests Helgrind's recognition of bus-lock or atomic sequences on many architectures.

## Risks
Unsupported architectures hit `#error`. Incorrect inline assembly constraints can cause build or runtime failures. The test is architecture-sensitive by design.

## Test/Build Signals
Expected stdout is `x = 2`, and Helgrind should not report a race on `x`.
