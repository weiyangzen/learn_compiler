# Research: sources/rust/tests/rustdoc-html/recursion3.rs

## Purpose

`sources/rust/tests/rustdoc-html/recursion3.rs` is a Rust rustdoc HTML test fixture for rustdoc HTML rendering, centered on the `recursion3` case.

## Important APIs/Data Structures

Declared Rust items observed in the fixture:
- mod longhands
- fn computed_as_specified
- mod common_types
- mod computed

## Control Flow

Compiletest feeds this crate to rustdoc using the file-local `//@` directives. Rustdoc parses the declared items, expands macros where applicable, resolves links/imports/impls, and emits crate HTML plus support data. The observable control path is the rustdoc pipeline for rustdoc HTML rendering, not runtime execution of a binary.

## Dependencies

Dependencies and imports visible in the fixture:
- pub use super::*
- pub use super::common_types::computed::compute_CSSColor as to_computed_value
- pub use super::super::longhands::computed_as_specified as compute_CSSColor

## Integration Points

`sources/rust/tests/rustdoc-html/recursion3.rs` integrates with the Rust repository's `rustdoc-html` test suite. The report target is `Docs/researches/sources/rust/tests/rustdoc-html/recursion3.rs_research.md`, while the source file itself is the authoritative fixture used by compiletest. Category-level integration is rustdoc HTML rendering; neighboring files in the same directory usually exercise adjacent rustdoc regressions.

## Risks

Because this is a rustdoc HTML rendering fixture, small changes in rustdoc item classification, URL generation, CSS class names, or HTML structure can break expectations even when Rust code still compiles.

## Test/Build Signals

The main signal is successful inclusion in the rustdoc-html compiletest suite. A passing run means the fixture documents without unexpected diagnostics and any implicit generated-page expectations still hold.
