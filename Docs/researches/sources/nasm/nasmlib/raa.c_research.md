# Research: sources/nasm/nasmlib/raa.c

## Purpose
Implements a sparse random-access array that can grow beyond a single large allocation, storing either `int64_t` values or pointers.

## Important APIs/Data Structures
Exports `raa_free`, `raa_read`, `raa_read_ptr`, `raa_write`, and `raa_write_ptr`; creation is via macro/header helpers around the internal write path. `struct RAA` is a layered tree with leaf arrays of `union intorptr`.

## Control Flow
Reads descend existing layers and return zero/NULL for absent positions. Writes create a top-level layer when needed, add higher layers until the target position fits, allocate missing branches/leaves, and store the value in the final leaf slot.

## Dependencies
Depends on `nasmlib.h`, `raa.h`, `ilog2.h`, NASM assertions, and allocation helpers.

## Integration Points
Used where NASM maps sparse segment or symbol indexes to values, such as output backend relocation state.

## Risks
Only nonnegative half-range positions are asserted. Reads of absent values are indistinguishable from explicit zero/NULL writes.

## Test/Build Signals
Tests should write/read low, high, sparse, and pointer positions, then free without leaks under sanitizers.
