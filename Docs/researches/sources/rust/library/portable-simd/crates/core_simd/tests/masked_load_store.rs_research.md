# Research: sources/rust/library/portable-simd/crates/core_simd/tests/masked_load_store.rs

## Purpose
Checks safe masked contiguous load and store APIs for partial slices and out-of-bounds lane suppression.

## Important APIs/Data Structures
Uses `u8x4`, `Mask::from_array`, `Mask::splat`, `store_select`, `load_or`, and `load_select` from the SIMD prelude.

## Control Flow
The test starts with a seven-element byte array. It first stores through a two-element tail slice with a four-lane mask, proving out-of-bounds enabled lanes are dropped. It then stores all lanes into a longer subslice, and finally verifies `load_or` and `load_select` return fallback values for masked or out-of-bounds lanes.

## Dependencies
Depends on `core_simd::simd::prelude::*`, portable SIMD, and optional wasm browser test attributes.

## Integration Points
Directly validates the safe wrappers implemented in `vector.rs` around `simd_masked_load` and `simd_masked_store`, especially the internal `mask_up_to(slice.len())` behavior.

## Risks
The test covers a compact `u8x4` scenario, so it is a focused regression test rather than exhaustive element/lane coverage. Incorrect bounds masking would be memory unsafe and may not always manifest as a deterministic assertion failure outside sanitizing interpreters.

## Test/Build Signals
Passing confirms expected masked load/store semantics for disabled lanes, short slices, and fallback values on native and wasm test runners.
