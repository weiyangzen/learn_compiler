# Research: sources/rust-clippy/tests/ui/await_holding_refcell_ref.rs

## Purpose
Clippy UI fixture for compile-test diagnostics and suggestion stability; directly names Clippy lints such as `await_holding_refcell_ref`, and `manual_async_fn`.

## Important APIs/Data Structures
functions: `bad`, `bad_mut`, `good`, `baz`, `also_bad`, `less_bad`, `not_good`, `block_bad`, and `main`; crate/item attributes include `warn(clippy::await_holding_refcell_ref)`, and `allow(clippy::manual_async_fn)`.

## Control Flow
`main` is the primary compile-test entry point; it sequences representative expressions rather than implementing runtime behavior; helper functions provide alternate lint contexts, generic signatures, trait methods, or suppression cases; async blocks/functions are present so the fixture covers lowered future state and await-sensitive lint logic.

## Dependencies
uses `std::cell::RefCell`.

## Integration Points
compile-test directives are embedded, including `//~^ await_holding_refcell_ref`; integrates with Clippy UI testing through expected diagnostics, revisions, and stderr normalization.

## Risks
renaming or reclassifying the referenced lint names would require fixture and expected-output updates; small syntax edits may intentionally affect exact diagnostic spans and suggestion applicability.

## Test/Build Signals
the `//@` and `//~` comments are compile-test signals for revisions, auxiliary builds, and diagnostic expectations; crate-level lint attributes configure which Clippy or rustc diagnostics should be active; passing behavior is checked by the regular Clippy UI compile-test harness and expected output files; source size is 1644 bytes across 95 lines.
