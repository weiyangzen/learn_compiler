# Research: sources/rust/compiler/rustc_middle/src/mir/interpret/allocation/init_mask/tests.rs

## Purpose
This file contains unit tests for `InitMask`, focusing on lazy/materialized representation transitions and growth behavior around unused block capacity.

## Important APIs/Data Structures
The tests exercise `InitMask::new`, `InitMask::set_range`, `InitMask::get`, `InitMask::is_range_initialized`, and `InitMask::range_as_init_chunks`. Helper `materialized_block_count` inspects `InitMaskBlocks` to distinguish lazy masks from materialized `InitMaskMaterialized` blocks.

## Control Flow
`uninit_mask` verifies setting isolated and range bytes in an initially uninitialized mask. `materialize_mask_within_range` forces materialization by changing only part of a mask. The growth tests cover full overwrite, same-state lazy growth, mixed-state materialized growth, overlapping out-of-bounds writes, relazification after full overwrite, and same-state growth outside current block capacity.

## Dependencies
The tests depend on the parent module's private types through `use super::*`, `Size`, and `alloc_range`.

## Integration Points
These tests are compiled through `#[cfg(test)] mod tests;` in `init_mask.rs`. They directly validate representation choices that `Allocation` relies on for uninitialized-byte tracking.

## Risks
The tests intentionally inspect private representation, so legitimate representation changes require test updates. They focus on growth and materialization but do not cover every `find_bit`, chunk iteration, or copy-application edge case.

## Test/Build Signals
Running the rustc_middle unit tests should execute these cases. Passing tests signal correct behavior for sparse growth within unused `u64` block bits, lazy-state preservation, and materialization transitions.
