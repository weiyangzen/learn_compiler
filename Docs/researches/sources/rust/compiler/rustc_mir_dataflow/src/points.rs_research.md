# Research: sources/rust/compiler/rustc_mir_dataflow/src/points.rs

## Purpose

`points.rs` provides a dense integer representation for MIR `Location`s so analyses can index program points compactly.

## Important APIs and Data Structures

- `DenseLocationMap` maps between `Location` and `PointIndex`.
- `statements_before_block` stores each block's starting dense index.
- `basic_blocks` maps each point back to its basic block.
- `PointIndex` is a newtype index for dense MIR points.

## Control Flow

`DenseLocationMap::new` counts `statements.len() + 1` points for each block, where the extra point is the terminator location, and builds both forward and reverse maps. Conversion from location to point adds the statement index to the block start. Conversion from point to location subtracts the block start recovered from the reverse map.

## Dependencies

The file depends on `rustc_index::{Idx, IndexVec}` and MIR `Body`, `BasicBlock`, and `Location`.

## Integration Points

Consumers that need point-indexed bitsets can use this map to bridge MIR locations with dense bitset indices. It is separate from the main dataflow framework but fits the same `Location` model.

## Risks

The mapping assumes each basic block has exactly one terminator point at `statements.len()`. Out-of-range bitset indices may appear from rounded bitset storage, so callers should use `point_in_range` when iterating raw bitsets.

## Test and Build Signals

Signals include round-trip conversion between `Location` and `PointIndex`, correct point counts for blocks with zero or many statements, and absence of panics from `to_location` assertions.
