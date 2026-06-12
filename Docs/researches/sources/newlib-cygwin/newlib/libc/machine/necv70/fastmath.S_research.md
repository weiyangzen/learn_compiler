# Research: sources/newlib-cygwin/newlib/libc/machine/necv70/fastmath.S

## Purpose

`fastmath.S` exposes NEC V70 fast math entry points backed directly by target floating-point instructions.

## Important APIs and Data Structures

The exported APIs are `_fast_sin`, `_fast_sinf`, `_fast_cos`, `_fast_cosf`, `_fast_tan`, `_fast_tanf`, `_fast_fabs`, `_fast_fabsf`, `_fast_sqrt`, `_fast_sqrtf`, inverse trig, hyperbolic, exponent, and logarithm variants. They use `[ap]` as the argument location and return through `r0` with `mov.d` for double or `mov.w` for float.

## Control Flow

Each function executes a single V70 floating operation such as `fsin.l`, `fcos.s`, or `flog10.l` in place on `[ap]`, moves the result to `r0`, and returns with no extra range handling.

## Dependencies

It depends on NEC V70 assembler support for the `f*.l` and `f*.s` instruction family and the ABI argument pointer register `ap`.

## Integration Points

The build fragment links these routines into the NEC V70 libc as non-standard fast math helpers.

## Risks

The `_fast_sinh` and `_fast_sinhf` entries use `fsin` instructions in the listed source, which is either intentional target naming or a potential semantic hazard. Hardware exception, errno, and libm edge-case behavior are not handled here.

## Test and Build Signals

Build signals are successful assembly of all fast math mnemonics. Runtime tests should compare results against libm for representative finite values and inspect edge cases such as NaN, infinity, and domain limits.
