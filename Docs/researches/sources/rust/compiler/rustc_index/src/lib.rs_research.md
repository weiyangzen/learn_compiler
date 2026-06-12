# Research: sources/rust/compiler/rustc_index/src/lib.rs

## Purpose

This file is the crate root for `rustc_index`. It declares modules, re-exports the main typed-index APIs, and defines helper macros used by compiler crates.

## Important APIs/Data Structures

Public exports include `Idx`, `IntoSliceIdx`, `IndexSlice`, `IndexVec`, and `newtype_index!`. Modules are `bit_set`, optional `interval`, private `idx`, private `slice`, and private `vec`. Macros are `static_assert_size!` and `indexvec!`.

## Control Flow

Feature attributes enable nightly-only features such as `stmt_expr_attributes`, `test`, `extend_one`, and `step_trait`. The crate conditionally compiles the `interval` module under `nightly`. `static_assert_size!` either emits a compile-time array-size assertion or becomes inert under randomized layouts.

## Dependencies

The file depends on sibling modules and re-exports `rustc_index_macros::newtype_index`. It is sensitive to crate features `nightly` and `rustc_randomized_layouts`.

## Integration Points

Most compiler crates import typed indices or bit sets through this crate root. `indexvec!` provides convenient `IndexVec::from_raw(vec![...])` construction while keeping the typed wrapper.

## Risks

Changing exports breaks downstream imports. Size assertions can hard-fail compilation when layouts change unless randomized layout support is enabled. Feature gates control which modules and trait impls exist.

## Test/Build Signals

Signals are crate compilation under default and feature-specific configurations, macro expansion use in tests, and downstream crates that depend on the exported names.
