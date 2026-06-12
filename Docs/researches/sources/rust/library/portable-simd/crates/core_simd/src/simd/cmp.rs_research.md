# Research: sources/rust/library/portable-simd/crates/core_simd/src/simd/cmp.rs

## Purpose
This file is the public comparison module entry point for portable SIMD.

## Important APIs/Data Structures
It declares submodules `eq` and `ord` and re-exports their contents, including `SimdPartialEq`, `SimdPartialOrd`, and `SimdOrd`.

## Control Flow
There is no runtime control flow. The module organizes comparison traits at compile time.

## Dependencies
It depends on sibling files `cmp/eq.rs` and `cmp/ord.rs`.

## Integration Points
The module is exposed through `simd::cmp` and re-exported in the prelude. Numeric traits, masks, selection, and examples use comparison traits from this namespace.

## Risks
Incorrect re-exporting would break public paths such as `simd::cmp::SimdPartialEq` and prelude imports.

## Test/Build Signals
Successful compilation of code using `use simd::cmp::*` or `use simd::prelude::*` validates this module.
