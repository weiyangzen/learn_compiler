# Research: sources/uclibc-ng/libm/arm/feholdexcpt.c

## Purpose

`feholdexcept` saves the current VFP environment, clears exception flags, and switches exceptions to non-stop mode.

## Important APIs and Data Structures

The public API is `feholdexcept(fenv_t *envp)`. It delegates the FPSCR update to `libc_feholdexcept_vfp` from `fenv_private.h`.

## Control Flow

It fails with `1` if VFP is missing. Otherwise the private helper snapshots FPSCR, clears `_FPU_MASK_EXCEPT`, writes FPSCR, and the wrapper returns zero.

## Dependencies

These ARM files depend on `<fenv.h>`, `<fpu_control.h>`, the ARM `fenv_t`/`fexcept_t`/`femode_t` layout, and `arm-features.h` for the `ARM_HAVE_VFP` runtime/compile-time capability check. Register access is via `_FPU_GETCW` and `_FPU_SETCW` against the VFP FPSCR.

## Integration Points

The file is part of the ARM libm fenv implementation exported to C99/POSIX callers. It must agree with the public `fenv.h` constants, the `fpu_control.h` bit assignments, and the private fast helpers used by libm kernels that temporarily change rounding or exception state.

## Risks

Primary risks are FPSCR bit-layout mismatches, silently unsupported VFP trap enables, and divergent no-VFP behavior between query and mutating functions. Callers also rely on exact C fenv return conventions, so error values must remain stable.

## Test and Build Signals

Useful signals are an ARM uClibc-ng libm build with `UCLIBC_HAS_FENV=y`, fenv conformance tests for all `FE_*` flags and rounding modes, and hardware or emulator runs that cover both VFP-present and no-VFP paths.
