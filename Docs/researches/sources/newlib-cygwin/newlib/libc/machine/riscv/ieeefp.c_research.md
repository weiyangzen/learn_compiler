# Research: sources/newlib-cygwin/newlib/libc/machine/riscv/ieeefp.c

## Purpose
Implements legacy IEEE floating-point control functions for RISC-V.

## Important APIs/Data Structures
Exports `fpgetmask`, `fpgetround`, `fpgetsticky`, `fpsetmask`, `fpsetround`, and `fpsetsticky`. Internal helpers read/write FCSR with `frcsr`/`fscsr` and translate between FCSR bits and `fp_rnd`/`fp_except` values.

## Control Flow
On hardware-float or Zfinx targets, getters read FCSR, setters preserve unrelated bits and update rounding/sticky fields. Mask operations are unsupported and return fixed values. Without floating support, getters return defaults and setters fail with `-1`.

## Dependencies
Includes `ieeefp.h` and depends on `__riscv_flen` or `__riscv_zfinx`.

## Integration Points
Bridges newlib's legacy `ieeefp.h` API to RISC-V FCSR behavior.

## Risks
Risks include unsupported exception masks, invalid rounding-mode handling, and preserving the correct FCSR bits when setting sticky flags or rounding mode.

## Test/Build Signals
Build signals include hard-float/Zfinx and soft-float variants. Tests should verify round-mode round trips, sticky flag translation, unsupported mask return values, and invalid rounding input.
