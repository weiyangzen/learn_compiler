# Research: sources/uclibc-ng/libm/metag/internal.h

## Purpose
This MetaG internal header centralizes small architecture-specific definitions shared by MetaG fenv routines.

## Important APIs/Data Structures
Includes: none found in this file. Defines/macros: none found in this file. Extern declarations: none found in this file. Notable implementation terms: none found in this file.

## Control Flow
There is no runtime flow. The file contributes preprocessor definitions or declarations that the neighboring C files compile into their register operations.

## Dependencies
This header depends on included public or internal headers (none found in this file) and on the architecture/compiler providing the register or inline-assembly features named by its macros. It is itself a dependency of neighboring libm C files rather than a linked object.

## Integration Points
It is included by MetaG exception clear, enable, disable, hold, set-flag, and set-environment code so those files use the same private constants.

## Risks
Because the header is shared by several fenv operations, an incorrect private constant or prototype can break multiple APIs consistently rather than causing an isolated compile error.

## Test/Build Signals
Build signals include successful compilation of every including libm translation unit under the relevant architecture. Runtime signals come from libm/fenv tests that verify exception flags, rounding mode changes, NaN/Inf classification, and preservation/restoration of floating-point environments.
