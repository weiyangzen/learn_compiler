# Research: sources/uclibc-ng/libm/arm/fraiseexcpt.c

## Purpose

`feraiseexcept` raises requested ARM VFP floating-point exceptions by executing small single-precision operations that trigger the hardware flags and traps.

## Important APIs and Data Structures

The API is `feraiseexcept(int excepts)`. It uses volatile inline assembly with generic coprocessor mnemonics, local `float` constants such as zero, one, `FLT_MAX`, `FLT_MIN`, and temporary `fpscr` readbacks to force synchronous exception delivery.

## Control Flow

It fails only for non-empty requests when VFP is absent. For VFP it checks each requested flag in a fixed order: invalid, divide-by-zero, overflow, underflow, then inexact. Each block loads operands, executes a VFP operation, and reads FPSCR after the operation.

## Dependencies

These ARM files depend on `<fenv.h>`, `<fpu_control.h>`, the ARM `fenv_t`/`fexcept_t`/`femode_t` layout, and `arm-features.h` for the `ARM_HAVE_VFP` runtime/compile-time capability check. Register access is via `_FPU_GETCW` and `_FPU_SETCW` against the VFP FPSCR.

## Integration Points

The file is part of the ARM libm fenv implementation exported to C99/POSIX callers. It must agree with the public `fenv.h` constants, the `fpu_control.h` bit assignments, and the private fast helpers used by libm kernels that temporarily change rounding or exception state.

## Risks

Primary risks are FPSCR bit-layout mismatches, silently unsupported VFP trap enables, and divergent no-VFP behavior between query and mutating functions. Callers also rely on exact C fenv return conventions, so error values must remain stable.

## Test and Build Signals

Useful signals are an ARM uClibc-ng libm build with `UCLIBC_HAS_FENV=y`, fenv conformance tests for all `FE_*` flags and rounding modes, and hardware or emulator runs that cover both VFP-present and no-VFP paths.
