# Research: sources/newlib-cygwin/newlib/libc/stdlib/rand48.c

## Purpose
Contains the core 48-bit linear congruential step used by the rand48 family and the public documentation block for the family.

## Important APIs/Data Structures
Exports `__dorand48(struct _reent *, unsigned short xseed[3])`. Rand48 state consists of a 3-word seed, 3-word multiplier, and 16-bit addend mapped by `rand48.h` to `_reent` fields.

## Control Flow
`__dorand48` ensures rand48 state exists, computes the low, middle, and high 16-bit products with carries, then overwrites `xseed` with the next 48-bit seed.

## Dependencies
Includes `rand48.h`, which supplies `_REENT_CHECK_RAND48` and state macros.

## Integration Points
Used by `nrand48.c` and the other rand48 generator files. Seed-reset files such as `seed48.c` and `srand48.c` control the state this function consumes.

## Risks
Correctness depends on exact 16-bit chunk arithmetic and carry propagation. Any ABI change to `_reent` rand48 fields changes all family members.

## Test/Build Signals
Known POSIX/SUS rand48 vectors are the main signal. Tests should include user-supplied seeds, internal-state generators, and multiplier/addend reset after seeding.
