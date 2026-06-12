# Research: sources/uclibc-ng/libm/arm/fegetmode.c

## Purpose

`fegetmode` stores the current ARM floating-point control-mode word without treating missing VFP as an error.

## Important APIs and Data Structures

The API is `fegetmode(femode_t *modep)`. `femode_t` directly receives the FPSCR control word when VFP is available.

## Control Flow

The function checks `ARM_HAVE_VFP`; if true, it reads FPSCR into `*modep`. It always returns zero, making no-VFP a no-op control-mode query.

## Dependencies

These ARM files depend on `<fenv.h>`, `<fpu_control.h>`, the ARM `fenv_t`/`fexcept_t`/`femode_t` layout, and `arm-features.h` for the `ARM_HAVE_VFP` runtime/compile-time capability check. Register access is via `_FPU_GETCW` and `_FPU_SETCW` against the VFP FPSCR.

## Integration Points

The file is part of the ARM libm fenv implementation exported to C99/POSIX callers. It must agree with the public `fenv.h` constants, the `fpu_control.h` bit assignments, and the private fast helpers used by libm kernels that temporarily change rounding or exception state.

## Risks

Primary risks are FPSCR bit-layout mismatches, silently unsupported VFP trap enables, and divergent no-VFP behavior between query and mutating functions. Callers also rely on exact C fenv return conventions, so error values must remain stable.

## Test and Build Signals

Useful signals are an ARM uClibc-ng libm build with `UCLIBC_HAS_FENV=y`, fenv conformance tests for all `FE_*` flags and rounding modes, and hardware or emulator runs that cover both VFP-present and no-VFP paths.
