# Research: sources/yasm/m4/inttypes-pri.m4

## Purpose
Checks whether `<inttypes.h>` defines PRI format macros for `intmax_t`.

## Important APIs/Data Structures
Defines `gt_INTTYPES_PRI` and `PRI_MACROS_BROKEN`/related config behavior.

## Control Flow
Compiles code including integer headers and using `PRIdMAX`-style macros to decide if format macros are available and correct.

## Dependencies
Autoconf compile checks and integer header probes.

## Integration Points
Integrates portable printf format handling for translated messages and diagnostics.

## Risks
Risk is macros hidden unless feature macros are set, or compiler/library disagreement.

## Test/Build Signals
Signal is configure result for inttypes PRI macro usability.
