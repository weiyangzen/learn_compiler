# Research: sources/rust/library/core/src/prelude/mod.rs

## Purpose

This file defines the edition-specific `core::prelude` modules used by `#![no_std]` crates. It keeps the base v1 prelude reusable while layering later edition additions such as iterator conversion traits, fallible conversion traits, and future traits.

## Important APIs and Data Structures

- `pub mod v1` contains the first core prelude version.
- `rust_2015` and `rust_2018` re-export `v1`.
- `rust_2021` re-exports `v1`, `FromIterator`, `TryFrom`, and `TryInto`.
- `rust_2024` re-exports `v1`, the 2021 additions, and `Future`/`IntoFuture`.
- `rust_future` is hidden and unstable, currently matching the 2024 shape for future prelude experimentation.
- The module uses `#[doc(no_inline)]` to keep re-export documentation behavior controlled.

## Control Flow

There is no runtime control flow. The file is a stable re-export map selected by edition and compiler prelude injection. Each edition module is a static namespace whose contents are imported by default in the relevant language edition.

## Dependencies

The file depends on `core::prelude::v1`, `crate::iter::FromIterator`, `crate::convert::{TryFrom, TryInto}`, and `crate::future::{Future, IntoFuture}`. It also depends on stability attributes and rustfmt suppression because order and grouping are intentionally preserved.

## Integration Points

The compiler and standard library prelude machinery use these modules to decide which names are in scope by default for `no_std` code. `std` can mirror or extend this structure. Edition migration depends on these modules staying compatible: adding names to a prelude can affect method resolution and trait imports for all crates in that edition.

## Risks

Prelude changes have high compatibility risk because every crate implicitly imports these symbols. Adding a trait can alter method resolution, introduce ambiguity, or shadow user-defined names. The file intentionally avoids formatting churn so re-export order remains reviewable. Incorrect stability attributes would expose edition additions too early or document them incorrectly.

## Test and Build Signals

Signals include successful `core` build, edition UI tests for implicit imports, rustdoc checks for prelude pages, stability checking, and crater-style compatibility testing for new prelude entries. Compile tests should cover `FromIterator`, `TryFrom`/`TryInto`, and `Future`/`IntoFuture` availability by edition.
