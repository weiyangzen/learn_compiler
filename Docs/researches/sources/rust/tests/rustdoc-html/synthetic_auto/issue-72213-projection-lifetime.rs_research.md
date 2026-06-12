# Research: sources/rust/tests/rustdoc-html/synthetic_auto/issue-72213-projection-lifetime.rs

## Purpose

`sources/rust/tests/rustdoc-html/synthetic_auto/issue-72213-projection-lifetime.rs` is a Rust rustdoc HTML test fixture for synthetic auto-trait rendering, centered on the `issue-72213-projection-lifetime` case.

## Important APIs/Data Structures

Declared Rust items observed in the fixture:
- struct Lines
- struct Words
- impl
- type Item
- fn next

## Control Flow

Compiletest feeds this crate to rustdoc using the file-local `//@` directives. Rustdoc parses the declared items, expands macros where applicable, resolves links/imports/impls, and emits crate HTML plus support data. The observable control path is the rustdoc pipeline for synthetic auto-trait rendering, not runtime execution of a binary.

## Dependencies

Dependencies and imports visible in the fixture:
- No explicit imports or auxiliary crate dependencies were found; the fixture depends on rustdoc, compiletest, and the standard/prelude environment.

## Integration Points

`sources/rust/tests/rustdoc-html/synthetic_auto/issue-72213-projection-lifetime.rs` integrates with the Rust repository's `rustdoc-html` test suite. The report target is `Docs/researches/sources/rust/tests/rustdoc-html/synthetic_auto/issue-72213-projection-lifetime.rs_research.md`, while the source file itself is the authoritative fixture used by compiletest. Category-level integration is synthetic auto-trait rendering; neighboring files in the same directory usually exercise adjacent rustdoc regressions.

## Risks

Because this is a synthetic auto-trait rendering fixture, small changes in rustdoc item classification, URL generation, CSS class names, or HTML structure can break expectations even when Rust code still compiles.

## Test/Build Signals

The main signal is successful inclusion in the rustdoc-html compiletest suite. A passing run means the fixture documents without unexpected diagnostics and any implicit generated-page expectations still hold.
