# Research: sources/newlib-cygwin/newlib/libm/machine/amdgcn/amdgcnmach.h

## Purpose
Provides common AMDGCN vector libm machine definitions, fdlibm-style bit macros, classification constants, and math helper declarations.

## Important APIs/Data Structures
Defines vector `EXTRACT_WORDS`, `INSERT_WORDS`, high/low word getters and setters, float word macros, IEEE limit macros, constants `NUM`, `NAN`, `INF`, `__PI`, `__SQRT_HALF`, and helper union types such as `udouble`.

## Control Flow
Most behavior is macro-expanded in callers: vector floats are reinterpreted as integer lanes, conditionally modified under masks, and merged back into vector results.

## Dependencies
Includes `<errno.h>`, `<sys/types.h>`, `<machine/ieeefp.h>`, and `amdgcn_veclib.h`; it carries assumptions from fdlibm and newlib mathfp code.

## Integration Points
This is the common include for AMDGCN vector math files and centralizes bit manipulation, constants, and error helpers.

## Risks
A bad cast, mask merge, endian assumption, or denormal-mode macro affects many routines. Constants must match the target floating-point ABI.

## Test/Build Signals
Build signal is successful inclusion by all vector files. Tests should stress NaN, infinity, subnormal, and signed-zero classification across mixed lanes.
