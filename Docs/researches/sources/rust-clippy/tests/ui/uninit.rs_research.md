# Research: sources/rust-clippy/tests/ui/uninit.rs

## Purpose

This UI test checks `uninit_assumed_init` around `MaybeUninit::uninit().assume_init()`, distinguishing invalid initialization from ZST, `MaybeUninit`, array, union, and tuple cases that are intentionally accepted.

## Important APIs/Data Structures

Primary lint surface: `clippy::let_unit_value`. Functions: `main`, `polymorphic`, `polymorphic_maybe_uninit_array`, `polymorphic_maybe_uninit`. Unions: `MyOwnMaybeUninit`. Imports and extern crates include `std::mem::MaybeUninit`.

## Control Flow

`main` drives the primary positive and negative examples. Expected diagnostics are encoded with 3 `//~` annotations.

## Dependencies

UI directives/features: `[feature(stmt_expr_attributes)`. Code dependencies are local/std paths or listed extern crates: `std::mem::MaybeUninit`.

## Integration Points

The file is consumed by Clippy's UI test harness as `sources/rust-clippy/tests/ui/uninit.rs`. Inline `//~` comments bind expected diagnostics to nearby spans, crate-level `warn` or `deny` attributes enable the target lint, and any `//@` directives configure revisions, aux builds, rustfix behavior, or compile flags for this fixture only.

## Risks

unsafe code and raw pointers make automatic suggestions higher risk; initialization validity depends on type layout and uninhabited or zero-sized details.

## Test/Build Signals

Important signals: 3 expected diagnostic annotations. Most common expected diagnostics: `uninit_assumed_init` (3). A passing run means the fixture compiles or fails exactly as annotated and Clippy emits no extra diagnostics beyond the checked expectations.
