# Research: sources/uclibc-ng/libc/sysdeps/linux/xtensa/bits/xtensa-config.h

## Purpose

Captures Xtensa core configuration features used by low-level libc code.

## Important APIs/Data Structures

Defines configuration macros such as `XCHAL_HAVE_NSA`, `XCHAL_HAVE_LOOPS`, `XCHAL_NUM_AREGS`, `XCHAL_HAVE_S32C1I`, and `XCHAL_HAVE_EXCLUSIVE`, using compiler-defined feature macros when available.

## Control Flow

Preprocessor branches select hardware features at compile time, especially for atomic and window-spill code.

## Dependencies

Depends on Xtensa compiler target macros and core configuration.

## Integration Points

Integrated with `bits/atomic.h`, `windowspill.S`, and any code that needs core capability checks.

## Risks

Feature mismatches can emit unsupported instructions or miss optimized primitives.

## Test/Build Signals

Signals are cross-builds for cores with different atomic/window configurations and assembly validation.
