# Research: sources/newlib-cygwin/newlib/libc/machine/arm/strlen.S

## Purpose
Acts as the ARM `strlen` selector, including a size-oriented Thumb implementation or the speed-oriented ARMv7/DSP implementation when the target supports it.

## Important APIs/Data Structures
The file itself exports no algorithm except through included siblings. Its important inputs are preprocessor macros for size preference, Thumb ISA level, `__thumb__`, `__thumb2__`, and `__ARM_FEATURE_DSP`.

## Control Flow
Preprocessor control chooses `strlen-thumb2-Os.S`, `strlen-thumb1-Os.S`, `strlen-armv7.S`, or leaves implementation to `strlen-stub.c`/generic C. The selected include provides the final `strlen` symbol.

## Dependencies
Depends on `arm-acle-compat.h` and sibling files in the ARM machine directory. It coordinates with `strlen-stub.c`, which supplies fallback branches not handled here.

## Integration Points
Integrated into the ARM machine libc build as the central selection point for `strlen`. Correctness is about choosing exactly one implementation for each ARM build configuration.

## Risks
Configuration drift is the main risk: wrong feature detection can cause duplicate symbols, missing symbols, or illegal instructions for a target. Size/speed policy changes must be reflected both here and in the stub.

## Test/Build Signals
Build matrix tests should cover size Thumb-1, size Thumb-2, speed Thumb-1 fallback, DSP fast path, and generic/stub fallback cases.
