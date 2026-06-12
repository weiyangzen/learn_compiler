# Research: sources/rust/tests/ui/imports/import-crate-with-invalid-spans/auxiliary/crate_with_invalid_spans.rs

## Purpose

`sources/rust/tests/ui/imports/import-crate-with-invalid-spans/auxiliary/crate_with_invalid_spans.rs` is a UI test source or auxiliary crate in the Rust compiler UI suite focused on imports and name resolution. Its purpose is to lock down parser, resolver, type-checker, lint, or diagnostic behavior for the scenario named by `crate_with_invalid_spans.rs`.

## Important APIs and Data Structures

- Module declarations: `crate_with_invalid_spans_macros`.
- Functions and entry points include `exported_generic`.

## Control Flow

The file is compiled as a crate root or auxiliary crate; rustc processes attributes, expands macros, builds modules/imports, and then type-checks the reachable items. Name resolution walks extern prelude entries, `extern crate` aliases, nested `use` trees, glob imports, and local module scopes before diagnostics or lint checks are emitted.

## Dependencies

- Compile flags affect the test: `compile-flags: -g`.

## Integration Points

The report target integrates with Rust’s `tests/ui` compiletest harness as a UI test source or auxiliary crate. Because it is under an `auxiliary` directory, other UI tests can build it first and link or import it via `aux-build` directives. Compiler subsystems touched include parsing/attribute handling, macro expansion when present, name resolution, type checking, lints, and diagnostic rendering.

## Risks

- Behavior is intentionally narrow: small edits can change the imports and name resolution regression signal or invalidate expected diagnostics.
- Import ordering, glob ambiguity, extern-prelude shadowing, and privacy are sensitive to resolver implementation details.

## Test and Build Signals

- Primary signal: compiletest should classify this as a UI test source or auxiliary crate and compare any expected diagnostics/output for `sources/rust/tests/ui/imports/import-crate-with-invalid-spans/auxiliary/crate_with_invalid_spans.rs`.
- Relevant compile flags: `compile-flags: -g`.
