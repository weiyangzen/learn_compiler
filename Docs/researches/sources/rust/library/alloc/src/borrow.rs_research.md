# Research: sources/rust/library/alloc/src/borrow.rs

## Purpose
This file implements borrowed-to-owned conversion support and the clone-on-write `Cow` smart pointer for the `alloc` crate. It re-exports core borrowing traits and provides allocation-aware owned conversion behavior for borrowed data.

## Important APIs and Data Structures
`ToOwned` generalizes `Clone` from `&T -> T` to borrowed unsized data such as `str` and slices, with associated type `Owned: Borrow<Self>`, `to_owned`, and `clone_into`. The blanket impl for `T: Clone` returns/clones `T`.

`Cow<'a, B>` has `Borrowed(&'a B)` and `Owned(<B as ToOwned>::Owned)` variants. Public methods include unstable associated functions `is_borrowed` and `is_owned`, stable `to_mut`, and `into_owned`.

Trait impls cover `Borrow`, `Clone`, `Deref`, selected unsafe `DerefPure`, `Eq`, `Ord`, `PartialEq`, `PartialOrd`, `Debug`, `Display`, `Default`, `Hash`, `AsRef`, and string concatenation via `Add`/`AddAssign` when global OOM handling is available.

## Control Flow
`Cow::to_mut` clones borrowed data into owned storage only when mutation is requested, then returns the owned mutable reference. `into_owned` clones borrowed data or moves owned data. `Clone` preserves borrowed references and deep-clones owned values through `Borrow` and `ToOwned`; `clone_from` reuses existing owned allocation when both sides are owned.

String `AddAssign` optimizes empty left/right cases and converts a borrowed left side into a `String` with combined capacity before appending.

## Dependencies
The file depends on `core::borrow::{Borrow, BorrowMut}`, comparison/hash/ops traits, `DerefPure`, `crate::fmt`, and `crate::string::String` when allocation is available.

## Integration Points
`Cow` is used across standard-library APIs that can accept borrowed data but may need ownership later. `ToOwned` underpins conversions for strings, slices, and clone-on-write containers. The trait impls make `Cow` participate in normal formatting, hashing, ordering, borrowing, and string concatenation APIs.

## Risks
`DerefPure` is unsafe and intentionally limited to trusted owned/borrowed relationships. The `ToOwned` contract requires `Owned: Borrow<Self>`; incorrect implementations can make `Cow` deref or comparisons unsound semantically. Clone-on-write can allocate unexpectedly in `to_mut`, `into_owned`, or string concatenation. Const-bound comments show disabled const conversion work due to inference regressions.

## Test and Build Signals
Tests should cover borrowed-to-owned transitions, clone reuse, formatting/comparison/hash equivalence between borrowed and owned values, string `AddAssign` edge cases, and cfg builds without global OOM handling. Doctests embedded in the file exercise common `Cow` and `ToOwned` behavior.
