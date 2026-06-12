# Research: sources/valgrind/none/tests/s390x/rounding.h

## Purpose
`rounding.h` centralizes s390x rounding-mode constants used by floating-point instruction tests.

## Important APIs/Data Structures
It defines M3 instruction rounding-mode constants such as `M3_BFP_ROUND_PER_FPC`, nearest-away, nearest-even, zero, positive infinity, negative infinity, and prepare-short. It also defines FPC rounding-mode constants with their control-register encodings.

## Control Flow
There is no runtime control flow; this is a constant header with include guards.

## Dependencies
It has no external include dependencies.

## Integration Points
Floating-point tests include this header when constructing instruction fields or FPC values for rounding behavior.

## Risks
Constants must match architecture encodings exactly. Mixing M3 field constants with FPC constants would produce wrong tests because the numeric encodings differ.

## Test/Build Signals
There is no standalone build signal. Consumers validate the constants indirectly through expected floating-point outputs and condition codes.
