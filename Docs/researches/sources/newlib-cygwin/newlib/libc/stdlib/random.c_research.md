# Research: sources/newlib-cygwin/newlib/libc/stdlib/random.c

## Purpose
Implements XSI `random` and `srandom` as aliases in behavior to Newlib's `rand` generator.

## Important APIs/Data Structures
Exports `srandom(unsigned int)` and `random(void)` unless `_REENT_ONLY`. Uses `_REENT_RAND_NEXT(reent)` as the generator state.

## Control Flow
`srandom` stores the seed in `_REENT_RAND_NEXT`. `random` advances the same 64-bit LCG as `rand.c` and returns the high bits masked by `RAND_MAX` as `long int`.

## Dependencies
Includes `<stdlib.h>` and `<reent.h>`.

## Integration Points
Shares state and algorithm with `rand`/`srand`, so calls to one API family affect the other.

## Risks
This is not the BSD additive-feedback `random` algorithm some software may expect. Thread safety follows the same limitations as `rand`.

## Test/Build Signals
Build omits symbols under `_REENT_ONLY`. Tests should verify shared state with `rand`, deterministic sequences after `srandom`, and return range.
