# Research: sources/rust/library/core/src/range/legacy.rs

## Purpose

This file provides a transitional `core::range::legacy` module that reexports the existing legacy range types from `core::ops`. It lets the new replacement range module refer to old range structs explicitly while range syntax still constructs the legacy forms.

## Important APIs/data structures

- `pub use crate::ops::{Range, RangeFrom, RangeInclusive, RangeToInclusive};` is the only public API.
- The module-level docs explain that these legacy types are equivalent to the types in `core::ops` and are expected to be replaced by the parent `core::range` types.

## Control flow

There is no runtime control flow. The file is a documentation wrapper around a `pub use`.

## Dependencies

- Depends only on `crate::ops::{Range, RangeFrom, RangeInclusive, RangeToInclusive}`.
- The parent `range.rs` module marks this module unstable with `new_range_api_legacy`.

## Integration points

- Used by `range.rs` for conversions between new and legacy range types.
- Used by `range/iter.rs` as the backing iterator state for `RangeIter` and `RangeInclusiveIter`.
- Gives implementation code a clear namespace for legacy range forms during the future-edition migration.

## Risks

- Because this is a reexport, any behavioral or representation changes in `core::ops` range types flow through immediately.
- Removing or renaming this module before all conversions and iterator wrappers are migrated would break the new range API internals.
- The transitional naming may confuse users if exposed broadly; feature gating in the parent module controls this.

## Test/build signals

- Build tests should verify that `core::range::legacy::*` resolves to the `core::ops` range types under the correct feature gate.
- Conversion and iterator tests in `range.rs` and `range/iter.rs` indirectly validate this reexport.
- The file itself has no executable logic or direct test surface beyond documentation and namespace availability.
