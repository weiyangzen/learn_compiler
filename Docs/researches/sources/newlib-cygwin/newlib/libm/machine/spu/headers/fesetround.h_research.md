# Research: sources/newlib-cygwin/newlib/libm/machine/spu/headers/fesetround.h

## Purpose

`fesetround.h` implements `_fesetround`, validating and applying SPU rounding-mode encodings to selected FPSCR elements.

## Important APIs/Data Structures

- Public inline: `int _fesetround(int mode)`.
- Defines `FE_MASK_ROUND`, `SMALL`, and `LARGE` to validate compact and element-specific encodings.
- Uses vector tables for valid element 0 and element 1 modes, a range check for combined modes, and FPSCR selection masks.

## Control Flow

The function splats the requested mode, builds a validity mask from explicit element-specific constants and the combined range, gathers failure state, reads current FPSCR, shifts the requested mode into FPSCR round-bit positions, masks by requested element selection bits, preserves current FPSCR on invalid input, writes the selected FPSCR, and returns nonzero on failure.

## Dependencies

It depends on `<spu_intrinsics.h>` and `<fenv.h>`. It does not use `fefpscr.h` because it edits the rounding field directly in FPSCR layout.

## Integration Points

It is the setter paired with `_fegetround` for SPU fenv rounding controls.

## Risks

The mode validation is compact but subtle: there are 24 valid values across combined and element-specific encodings. A missing constant or incorrect mask could either reject valid modes or alter the wrong FPSCR element.

## Test/Build Signals

Build signals are availability of all `__FE_*` constants. Runtime tests should try every documented valid mode plus invalid values below, inside gaps, and above the accepted ranges, verifying both return value and unchanged FPSCR on failure.
