# Research: sources/uclibc-ng/libm/arm/fesetmode.c

## Purpose

`fesetmode` installs ARM floating-point control modes while preserving status bits that are not part of the control mode.

## Important APIs and Data Structures

The API is `fesetmode(const femode_t *modep)`. It defines `FPU_STATUS_BITS` for NZCV, QC, IDC, and IEEE status flags, and uses `FE_DFL_MODE` for the default mode.

## Control Flow

It no-ops when VFP is absent. With VFP, it reads FPSCR, constructs either default control bits plus preserved reserved/status fields or the caller mode with status bits masked out, and writes FPSCR if non-NZCV bits changed.

## Dependencies

These ARM files depend on `<fenv.h>`, `<fpu_control.h>`, the ARM `fenv_t`/`fexcept_t`/`femode_t` layout, and `arm-features.h` for the `ARM_HAVE_VFP` runtime/compile-time capability check. Register access is via `_FPU_GETCW` and `_FPU_SETCW` against the VFP FPSCR.

## Integration Points

The file is part of the ARM libm fenv implementation exported to C99/POSIX callers. It must agree with the public `fenv.h` constants, the `fpu_control.h` bit assignments, and the private fast helpers used by libm kernels that temporarily change rounding or exception state.

## Risks

Primary risks are FPSCR bit-layout mismatches, silently unsupported VFP trap enables, and divergent no-VFP behavior between query and mutating functions. Callers also rely on exact C fenv return conventions, so error values must remain stable.

## Test and Build Signals

Useful signals are an ARM uClibc-ng libm build with `UCLIBC_HAS_FENV=y`, fenv conformance tests for all `FE_*` flags and rounding modes, and hardware or emulator runs that cover both VFP-present and no-VFP paths.
