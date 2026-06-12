# Research: sources/uclibc-ng/libc/sysdeps/linux/alpha/bits/mathdef.h

## Purpose
defines floating-point type characteristics for math headers.

## Important APIs/Data Structures
- Key macros/constants defined here include: `_MATH_H_MATHDEF`, `FP_ILOGB0`, `FP_ILOGBNAN`, `_COMPLEX_H_MATHDEF`, `_Mdouble_`, `__MATHCALL(function`, `args)`, `__MATHDECL(type`, `function`, `args)`, `__MATHDECL_1(type`, `function`, `args`, `alias)`, `__NO_LONG_DOUBLE_MATH`.
- Direct include/build inputs visible in the file: `bits/cmathcalls.h`.

## Control Flow
- is a glue unit whose control flow is determined by build inclusion, exported labels, or declarations rather than complex local branching
- Consumers do not execute this file directly; compile-time conditionals choose the definitions that downstream C and assembly code sees.

## Dependencies
- Direct includes or make includes: `bits/cmathcalls.h`.
- Local code calls or references helper APIs such as `__GNUC_PREREQ`, `__MATHCALL`, `__MATHDECL`, `__MATHDECL_1`.

## Integration Points
- Feeds the Linux `alpha` sysdeps layer, which supplies ABI constants, startup code, syscall glue, or register-layout definitions to the rest of libc.

## Risks
- Header constants and structure layouts are ABI: changing values or field order can break already-built applications and syscall translation.
- Preprocessor guards and feature-condition branches must match kernel and uClibc-ng configuration expectations across all supported build modes.

## Test/Build Signals
- Build signal: include the header through the public libc header path in a target build and verify no duplicate or missing definitions appear.
- Test signal: compile small ABI probes that validate constant values, structure sizes, and offsets against the target kernel headers expected by this tree.

