# Research: sources/newlib-cygwin/newlib/libc/stdlib/srand48.c

## Purpose
Implements rand48 seeding from a 32-bit `long` seed for internal-state rand48 generators.

## Important APIs/Data Structures
Exports `_srand48_r(struct _reent *, long)` and public `srand48(long)` unless `_REENT_ONLY`. Updates `_REENT_RAND48_SEED`, multiplier, and addend via `rand48.h` macros.

## Control Flow
The function checks rand48 state, sets the low seed word to `_RAND48_SEED_0`, stores the low and high 16 bits of `seed` into the upper seed words, and resets multiplier/addend defaults.

## Dependencies
Includes `rand48.h`.

## Integration Points
Controls sequences for internal-buffer rand48 functions and resets shared rand48 parameters after `lcong48`-style customization.

## Risks
Only 32 bits of the input seed are used, with the low 16 seed bits fixed. Casts from signed `long` are intentional but platform-width details matter.

## Test/Build Signals
Known sequence tests after `srand48` should verify state layout. Build should check wrapper omission under `_REENT_ONLY`.
