# Research: sources/rust-clippy/tests/ui-toml/declare_interior_mutable_const/ignore.rs

## Purpose
UI-TOML fixture that exercises Clippy behavior under the local `clippy.toml` configuration for this test directory; directly names Clippy lints such as `declare_interior_mutable_const`, and `borrow_interior_mutable_const`.

## Important APIs/Data Structures
functions: `new`, `unfrozen_variant`, `frozen_variant`, and `main`; structs: `Counted`; enums: `OptionalCell`; crate/item attributes include `warn(clippy::declare_interior_mutable_const)`, and `allow(clippy::borrow_interior_mutable_const)`.

## Control Flow
`main` is the primary compile-test entry point; it sequences representative expressions rather than implementing runtime behavior; helper functions provide alternate lint contexts, generic signatures, trait methods, or suppression cases.

## Dependencies
uses `core::cell::Cell`, `std::cmp::{Eq, PartialEq}`, `std::collections::{HashMap, HashSet}`, `std::hash::{Hash, Hasher}`, `std::ops::Deref`, and `std::sync::atomic::{AtomicUsize, Ordering}`.

## Integration Points
compile-test directives are embedded, including `//@compile-flags: --crate-name declare_interior_mutable_const_ignore`, and `//@check-pass`; runs with a colocated `clippy.toml` or inherited UI-TOML fixture configuration; integrates with Clippy UI testing through expected diagnostics, revisions, and stderr normalization.

## Risks
renaming or reclassifying the referenced lint names would require fixture and expected-output updates; configuration key defaults or TOML parsing changes can change whether diagnostics are emitted; small syntax edits may intentionally affect exact diagnostic spans and suggestion applicability.

## Test/Build Signals
the `//@` and `//~` comments are compile-test signals for revisions, auxiliary builds, and diagnostic expectations; crate-level lint attributes configure which Clippy or rustc diagnostics should be active; passing behavior is checked by the Clippy UI-TOML test harness using this source plus directory configuration; source size is 1104 bytes across 47 lines.
