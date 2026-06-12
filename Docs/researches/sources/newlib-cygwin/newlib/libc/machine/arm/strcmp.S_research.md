# Research: sources/newlib-cygwin/newlib/libc/machine/arm/strcmp.S

## Purpose
Acts as the ARM `strcmp` implementation selector, including the correct architecture-specific assembly body or deferring to the C fallback based on target ISA, profile, and size/speed options.

## Important APIs/Data Structures
The file does not define a new algorithm itself; it controls which included file exports `strcmp`. Key configuration macros include optimization-for-size flags, Thumb/Thumb-2 feature macros, ARM architecture/profile macros, DSP feature macros, and fallback comments for `strcmp-stub.c` or generic string code.

## Control Flow
Preprocessor branches first separate size-oriented builds from speed builds, then choose Thumb-1, ARMv6-M, ARMv7-M, ARMv7/DSP, ARMv6, or ARMv4 implementations. Unhandled cases are left to the companion stub/generic implementation.

## Dependencies
Depends on `arm-acle-compat.h` for normalized feature macros and on sibling files such as `strcmp-armv4.S`, `strcmp-armv4t.S`, `strcmp-armv6.S`, `strcmp-armv6m.S`, `strcmp-armv7.S`, and `strcmp-armv7m.S`.

## Integration Points
Integrated into the ARM machine libc build as the selection point for the public `strcmp` symbol. It must stay aligned with Makefile source inclusion and any C stub that supplies the symbol when no assembly include is selected.

## Risks
The risk is configuration drift: two files could define `strcmp`, or no file could define it, for a given compiler flag set. Incorrect feature tests can also assemble instructions unsupported by the target CPU.

## Test/Build Signals
Build matrix coverage is the main signal: size/speed, ARM/Thumb, v6-M, v7-M, DSP, and generic fallback configurations should each produce exactly one `strcmp` definition.
