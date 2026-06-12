# Research: sources/newlib-cygwin/newlib/libm/machine/spu/headers/fegetround.h

## Purpose

`fegetround.h` implements `_fegetround`, returning the SPU floating-point rounding mode encoded with element-selection bits.

## Important APIs/Data Structures

- Public inline: `int _fegetround()`.
- Defines `FE_MASK_ROUND` as `__FE_ROUND_ELE_0 | __FE_ROUND_ELE_1`.
- Reads element 0 of `spu_mffpscr()`, shifts by 8, masks four bits, and ORs in `FE_MASK_ROUND`.

## Control Flow

The function reads the FPSCR, extracts the rounding field from element 0, marks both rounding elements as selected, and returns the composed fenv rounding mode.

## Dependencies

It depends on `<spu_intrinsics.h>` and `<fenv.h>` for FPSCR access and mode constants.

## Integration Points

It pairs with `fesetround.h` and supplies the query side of SPU C99 rounding-mode support.

## Risks

The implementation assumes element 0 describes the active mode to report. Multi-element rounding modes are encoded specially, so generic fenv callers may need SPU-specific constants.

## Test/Build Signals

Runtime tests should set each valid mode with `_fesetround`, then verify `_fegetround` returns the expected encoding.
