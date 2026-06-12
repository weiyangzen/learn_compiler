# Research: sources/newlib-cygwin/newlib/libm/machine/i386/f_atan2.S

## Purpose

`sources/newlib-cygwin/newlib/libm/machine/i386/f_atan2.S` implements the i386 x87 fast helper `_f_atan2` for `double` inputs. It computes arctangent of y/x using `fpatan` without full fdlibm error handling.

## Important APIs/Data Structures

- Exported symbol: `_f_atan2` through `SYM()` from `i386mach.h`.
- ABI: cdecl stack arguments with result returned in x87 `st0`.
- Guard: omitted when `_SOFT_FLOAT` is defined.
- Key x87 operation: computes arctangent of y/x using `fpatan`.

## Control Flow

The function sets up an `ebp` stack frame, loads arguments from fixed stack offsets, loads double `y` and `x` from the stack, executes `fpatan`, and returns the x87 `st0` result, tears down the frame, and returns. It does not set `errno` or perform explicit domain checking.

## Dependencies

It depends on `i386mach.h` for symbol/register macros and on an assembler/toolchain that supports x87 instructions.

## Integration Points

The helper is listed by i386 `Makefile.inc` and is used as a machine-specific libm primitive or replacement for generic routines in hard-float i386 builds.

## Risks

The absence of errno and range checks means callers must accept raw x87 behavior for exceptional inputs. Stack offsets must match the cdecl ABI, and x87 stack cleanup must leave exactly one return value.

## Test/Build Signals

Build signals include successful assembly when `_SOFT_FLOAT` is unset and no emitted symbol when it is set. Runtime tests should compare normal results plus NaN, infinity, signed zero, and domain-edge behavior against expected i386 libm semantics.
