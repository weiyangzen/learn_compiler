# Research: sources/newlib-cygwin/winsup/cygwin/include/cygwin/kd.h

## Purpose
Defines keyboard metadata ioctl constants and mode values compatible with Linux `kd.h` consumers.

## Important APIs/Data Structures
Important declarations include functions none declared; structs none declared; typedefs none declared; and macros/constants `KDGKBMETA`, `KDSKBMETA`, `K_METABIT`, `K_ESCPREFIX`. The header role is Cygwin-private public ABI include.

## Control Flow
At compile time, the include path enters through the `_CYGWIN_KD_H_` guard; conditional blocks gate declarations on `_CYGWIN_KD_H_`; there is no runtime control flow in the header; its effect is compile-time constant, type, and layout selection.

## Dependencies
Cygwin runtime headers and Newlib type definitions.

## Integration Points
Integrates at compile time by supplying constants, typedefs, and layout definitions consumed by adjacent public headers and application source.

## Risks
macro value changes can silently alter caller behavior or wire-format interpretation; feature-test or architecture guards can expose different APIs across builds.

## Test/Build Signals
compile a translation unit that includes this header under C and C++ modes when linkage guards are present; preprocessor tests should confirm important constants remain available with expected values.
