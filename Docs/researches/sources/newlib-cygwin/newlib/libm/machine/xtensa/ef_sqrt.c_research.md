# Research: sources/newlib-cygwin/newlib/libm/machine/xtensa/ef_sqrt.c

## Purpose
Acts as the Xtensa machine hook for float square root when hardware FP sqrt is available.

## Important APIs/Data Structures
There is no local function body; the file enforces, by preprocessor condition, that the GCC built-in `__ieee754_sqrtf` path is used only for cores with `XCHAL_HAVE_FP_SQRT`.

## Control Flow
Compilation checks `XCHAL_HAVE_FP_SQRT`: false triggers a preprocessor error, true leaves the file as a marker for the built-in implementation path.

## Dependencies
Includes `xtensa/config/core-isa.h` for core feature macros.

## Integration Points
Selected by the Xtensa make conditional and used to override or stand in for the common libm float sqrt implementation on capable cores.

## Risks
If compiled for a core without hardware sqrt, the deliberate `#error` stops the build. If the compiler built-in contract changes, this file has no local fallback.

## Test/Build Signals
Build signal is successful compilation only when the configure probe and core header agree that FP sqrt exists.

## Source Notes
The listed source has 8 lines. Local includes: `xtensa/config/core-isa.h`. Local exported/defined functions detected: None visible in this file..

