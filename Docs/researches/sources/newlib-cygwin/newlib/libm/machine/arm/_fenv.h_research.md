# Research: sources/newlib-cygwin/newlib/libm/machine/arm/_fenv.h

## Purpose

This private ARM fenv header centralizes FPSCR access and rounding/exception masks for the ARM libm fenv implementation.

## Important APIs/Data Structures

- `vmrs_fpscr(__r)` reads the VFP FPSCR into a general register.
- `vmsr_fpscr(__r)` writes FPSCR.
- `_FPU_MASK_SHIFT` maps FE exception bits to FPSCR trap-enable bits.
- `_ROUND_MASK` enumerates supported rounding-mode bits.

## Control Flow

For hard-float builds, fenv C files include this header, read FPSCR, modify exception status, trap-enable, or rounding fields, and write FPSCR back. Under `__SOFTFP__`, the macros are not defined and callers usually compile to benign stubs.

## Dependencies

It includes `<fenv.h>` for `FE_*`, `fenv_t`, and `fexcept_t` definitions and assumes ARM VFP assembler support for `vmrs`/`vmsr`.

## Integration Points

All ARM fenv source files in this group include this header, so it is the shared contract between public fenv APIs and ARM FPSCR layout.

## Risks

Incorrect masks corrupt unrelated FPSCR bits or misreport enabled exceptions. The hard-float guard is critical because soft-float builds cannot assemble VFP control-register instructions.

## Test/Build Signals

Build signals include successful compilation of every ARM fenv file with and without `__SOFTFP__`. Runtime tests should verify FE flag clearing, raising, rounding mode transitions, and trap-enable reporting on VFP hardware or an accurate emulator.
