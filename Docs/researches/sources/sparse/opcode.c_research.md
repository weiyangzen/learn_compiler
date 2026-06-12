# Research: sources/sparse/opcode.c

## Purpose
`opcode.c` materializes the opcode metadata table used by sparse IR transformations.

## Important APIs/Data Structures
- Defines `const struct opcode_table opcode_table[OP_LAST]`.
- Expands `opcode.def` with the `OPCODE(OP, NG, SW, SG, TF, N, FL)` macro to fill per-opcode metadata: negate, swap, sign, float equivalent, arity, and flags.
- `OPCODE_RANGE` entries are ignored in this table initializer.

## Control Flow
There is no runtime control flow. The C preprocessor expands `opcode.def` into a designated-initializer table at compile time.

## Dependencies
It includes `opcode.h`, which defines `OP_LAST`, opcode enum values, and `struct opcode_table`. It depends on `opcode.def` being consistent with those definitions.

## Integration Points
`linearize.c` uses `opcode_table[opcode].to_float` through opcode mapping helpers. Optimizers can use negate/swap/sign/arity/flags metadata for canonicalization and simplification.

## Risks
Metadata errors in `opcode.def` affect every optimization using opcode transformations. Missing entries leave zeroed fields, which can silently produce bad opcode rewrites.

## Test/Build Signals
Build signal is successful expansion of `opcode.def`. Behavioral signals include tests for float opcode mapping, compare negation/swapping, signed/unsigned opcode conversion, and optimizer canonicalization using opcode flags.
