# Research: sources/valgrind/none/tests/x86/bt_everything.c

## Purpose
Stress-tests x86 bit test/set/reset/complement instructions in memory and register forms with varied bit offsets.

## Important APIs/Data Structures
`btsl_mem`, `btrl_mem`, `btcl_mem`, `btl_mem`, register equivalents, `myrandom`, `rol1`, `calloc`, and carry-flag capture via `setc` are central.

## Control Flow
`main` allocates a 200-byte block, applies 10000 random memory bit operations over offsets -800..799, hashes memory and carry results, then applies 1000 random register operations and prints final hashes.

## Dependencies
Depends on 32-bit x86 bit-test instructions and deterministic inline assembly behavior.

## Integration Points
Integrates with Valgrind x86 instruction semantics, memory addressing for negative bit offsets, and flag propagation.

## Risks
The test intentionally uses bit offsets near allocation boundaries; commented calls document cases that should or should not trigger memory errors. Correct base pointer restoration before `free` is essential.

## Test/Build Signals
Expected stdout contains deterministic `MEM-L` and `REG-L` final result lines.
