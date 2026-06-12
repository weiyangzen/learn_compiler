# Research: sources/rust-clippy/tests/ui-toml/min_rust_version/min_rust_version.rs

## Purpose
UI-TOML fixture that exercises Clippy behavior under the local `clippy.toml` configuration for this test directory; directly names Clippy lints such as `redundant_clone`, `unnecessary_operation`, `incompatible_msrv`, `manual_non_exhaustive`, `borrow_as_ptr`, and `manual_bits`.

## Important APIs/Data Structures
functions: `option_as_ref_deref`, `match_like_matches`, `match_same_arms`, `match_same_arms2`, `manual_strip_msrv`, `check_index_refutable_slice`, `map_clone_suggest_copied`, `borrow_as_ptr`, `manual_bits`, and `main`; enums: `E`, and `Ep`; macro invocations/definitions: `world!`, `assert_eq!`, `WORLD!`, and `println!`; crate/item attributes include `allow(clippy::redundant_clone, clippy::unnecessary_operation, clippy::incompatible_msrv)`, `warn(clippy::manual_non_exhaustive, clippy::borrow_as_ptr, clippy::manual_bits)`, `doc(hidden)`, and `non_exhaustive`.

## Control Flow
`main` is the primary compile-test entry point; it sequences representative expressions rather than implementing runtime behavior; helper functions provide alternate lint contexts, generic signatures, trait methods, or suppression cases; branching and loop constructs are intentionally shaped to expose the lint edge cases.

## Dependencies
uses `std::mem::{size_of, size_of_val}`, and `std::ops::Deref`.

## Integration Points
compile-test directives are embedded, including `//~^ map_clone`; runs with a colocated `clippy.toml` or inherited UI-TOML fixture configuration; integrates with Clippy UI testing through expected diagnostics, revisions, and stderr normalization.

## Risks
renaming or reclassifying the referenced lint names would require fixture and expected-output updates; configuration key defaults or TOML parsing changes can change whether diagnostics are emitted; small syntax edits may intentionally affect exact diagnostic spans and suggestion applicability.

## Test/Build Signals
the `//@` and `//~` comments are compile-test signals for revisions, auxiliary builds, and diagnostic expectations; crate-level lint attributes configure which Clippy or rustc diagnostics should be active; passing behavior is checked by the Clippy UI-TOML test harness using this source plus directory configuration; source size is 1938 bytes across 91 lines.
