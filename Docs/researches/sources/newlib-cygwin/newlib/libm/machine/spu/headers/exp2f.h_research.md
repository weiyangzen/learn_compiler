# Research: sources/newlib-cygwin/newlib/libm/machine/spu/headers/exp2f.h

## Purpose

`exp2f.h` implements scalar single-precision `_exp2f` for SPU-oriented libm. It computes `2^x` with integer/fraction decomposition and a Hastings-style polynomial for the fractional component.

## Important APIs/Data Structures

- Public inline: `float _exp2f(float x)`.
- Defines `M_LN2` if absent.
- Uses local unions for bit-level float/exponent construction and polynomial halves `hi` and `lo`.

## Control Flow

The function biases the input so a cast gives a ceiling-like integer `ix`, computes `frac = (ix - x) * ln(2)`, constructs `2^ix` directly in exponent bits, evaluates a seventh-order polynomial in two halves for `exp(-frac)`, multiplies integer and fractional pieces, then masks overflow to `0x7fffffff` and underflow to zero.

## Dependencies

It has no explicit include beyond local constants and scalar C operations. It relies on IEEE-like float bit layout and SPU single-precision conventions.

## Integration Points

`expf.h` implements `_expf` by calling `_exp2f(log2(e) * x)`, so this header is the scalar float exponential workhorse for base two and base e.

## Risks

The union bit manipulation is layout-dependent and uses clamped overflow rather than a portable infinity path. The polynomial is optimized for the reduced interval, so input reduction errors can dominate near integer boundaries.

## Test/Build Signals

Compile tests should include the header in scalar SPU math builds. Runtime tests should cover underflow below about `-127`, overflow above about `128`, exact integers, fractional values, and values routed through `_expf`.
