# Research: sources/rust/compiler/rustc_middle/src/mir/interpret/allocation/init_mask.rs

## Purpose
This file implements a compact byte-initialization bitmask for allocations, including lazy all-init/all-uninit states, materialized bit blocks, chunk iteration, and run-length copy support.

## Important APIs/Data Structures
`InitMask` stores `InitMaskBlocks` plus length. `InitMaskBlocks` is either `Lazy { state }` for uniform masks or `Materialized(InitMaskMaterialized)`. `InitMaskMaterialized` stores `Vec<u64>` blocks. `InitChunk` represents contiguous initialized or uninitialized ranges. `InitChunkIter` iterates alternating chunks. `InitCopy` stores run-length encoded initialization ranges for repeated copies.

## Control Flow
`is_range_initialized` rejects out-of-bounds and returns the first contiguous uninitialized range. `set_range` handles full overwrites lazily, same-state growth lazily, and otherwise materializes blocks, sets in-bounds ranges, and grows for partially or fully out-of-bounds writes. `find_bit` uses a fast block-skipping/trailing-zero implementation with a debug assertion against a slow reference implementation. `range_as_init_chunks` seeds iteration from the state at the start byte. `prepare_copy` run-length encodes chunks, and `apply_copy` either does a uniform overwrite or materializes and writes repeated alternating ranges.

## Dependencies
The file depends on `rustc_abi::Size`, the parent `AllocRange`, rustc no-context encoding derives, serialization traits, standard range/hash utilities, and the parent allocation hashing constants.

## Integration Points
`Allocation` uses `InitMask` to detect uninitialized reads, mark writes initialized/uninitialized, inspect const allocation state, and implement repeated memory copy. Codegen and interning rely on its encoding, hashing, and stable hashing.

## Risks
Off-by-one errors at block boundaries can misclassify initialization. Growth into unused bits is subtle because lazy masks can remain lazy only for uniform states. Partial hashing is performance-motivated but increases collision probability for very large masks, though equality still checks full data. `prepare_copy` panics on empty ranges.

## Test/Build Signals
The sibling tests cover uninit masks, materialization, same-state and mixed-state growth within unused bits, overlap growth, full-overwrite relazification, and growth outside capacity. Debug builds additionally compare fast and slow `find_bit`.
