# Research: sources/rust/library/portable-simd/crates/core_simd/tests/mask_ops.rs

## Purpose
Top-level integration test entry point for mask operator tests.

## Important APIs/Data Structures
Contains only `#![feature(portable_simd)]` and `mod mask_ops_impl;`; the actual mask operator test matrix is in `tests/mask_ops_impl`.

## Control Flow
Compilation of this test module loads `mask_ops_impl/mod.rs`, which imports `mask_macros.rs` and concrete mask-width modules. Runtime tests are all generated in those child modules.

## Dependencies
Depends on portable SIMD and the sibling `mask_ops_impl` module tree.

## Integration Points
Provides the cargo test target that wires all concrete mask operator suites into the core_simd test run.

## Risks
Because this file is only a module root, accidental module omission in `mask_ops_impl/mod.rs` would remove coverage without local changes here. It has no direct assertions of its own.

## Test/Build Signals
Passing this test target means all included child mask operator tests compile and run. A compile failure often indicates macro/module wiring issues.
