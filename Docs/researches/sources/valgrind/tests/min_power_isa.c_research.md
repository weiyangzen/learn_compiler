# Research: sources/valgrind/tests/min_power_isa.c

## Purpose
This probe checks whether the build/hardware combination is considered to support at least a requested POWER ISA level.

## Important APIs/Data Structures
The important variables are `isa_level`, `min_isa`, and optional `debug`. Compile-time macros such as `HAS_ISA_2_05`, `HAS_ISA_2_06`, `HAS_ISA_2_07`, `HAS_ISA_3_00`, and `HAS_ISA_3_1` map to numeric levels.

## Control Flow
`main` parses an ISA argument and optional `-debug`, assigns the highest compiled-in ISA level, compares the requested string against known levels, and returns 0 when the level is sufficient or 1 when not.

## Dependencies
Depends on C standard headers and compiler flags wired from `tests/Makefile.am` or other build logic.

## Integration Points
Used by POWER regression tests to require a minimum ISA before running instruction-specific cases.

## Risks
The file contains duplicate `HAS_ISA_3_00` checks assigning different levels, which may be intentional legacy handling or a bug. Build flags must stay synchronized with configure tests or the probe will underreport support.

## Test/Build Signals
Exit code is the runtime signal; `-debug` prints which macros were set for troubleshooting.
