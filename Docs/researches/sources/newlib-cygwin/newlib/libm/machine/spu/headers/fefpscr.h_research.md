# Research: sources/newlib-cygwin/newlib/libm/machine/spu/headers/fefpscr.h

## Purpose

`fefpscr.h` provides internal helpers that translate between newlib's compact `fenv_t` word and the SPU's 128-bit FPSCR vector layout.

## Important APIs/Data Structures

- Public internal inlines: `vec_uint4 __unpack_fpscr(fenv_t word)` and `fenv_t __pack_fpscr(vec_uint4 fpscr)`.
- Uses shuffle patterns, rotate masks, shifts, masks, and `spu_orx` to distribute or gather defined FPSCR bits.
- Includes `<spu_intrinsics.h>` and `<fenv.h>`.

## Control Flow

`__unpack_fpscr` promotes the scalar environment word, shuffles bytes into per-lane positions, rotates/masks defined fields, mirrors bytes, and applies an FPSCR mask. `__pack_fpscr` masks a vector FPSCR, shuffles selected bytes, shifts them into scalar positions, OR-reduces, and extracts the packed word.

## Dependencies

It depends on SPU intrinsics and fenv type/macro definitions. Other fenv headers depend on it for all environment and exception flag operations.

## Integration Points

This is the core bridge between C99 fenv APIs and hardware FPSCR manipulation in the SPU libm machine headers.

## Risks

The bit mapping is highly architecture-specific. A wrong shuffle, shift, or mask silently corrupts exception or rounding state. The comments state only 32 of 128 FPSCR bits are currently defined, so future hardware definitions could require updates.

## Test/Build Signals

Build tests should compile all fenv headers that include this file. Runtime tests should pack/unpack known `fenv_t` patterns and round-trip FPSCR state through get/set operations.
