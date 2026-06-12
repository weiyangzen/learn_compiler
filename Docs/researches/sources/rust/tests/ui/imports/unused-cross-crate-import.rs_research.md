# Research: sources/rust/tests/ui/imports/unused-cross-crate-import.rs

## Purpose

`sources/rust/tests/ui/imports/unused-cross-crate-import.rs` is a passing UI test in the Rust compiler UI suite focused on imports and name resolution. Its purpose is to lock down parser, resolver, type-checker, lint, or diagnostic behavior for the scenario named by `unused-cross-crate-import.rs`.

## Important APIs and Data Structures

- External crate entries: `unused_cross_crate_import_aux_1 as foo`, `unused_cross_crate_import_aux_2 as bar`.
- Import/re-export forms under test: `bar::baz`.
- Module declarations: `test`.
- Functions and entry points include `main`.

## Control Flow

Compilation starts from the crate root and, for run-pass tests, `main` executes the constructed expressions or assertions after name resolution and type checking succeed. Name resolution walks extern prelude entries, `extern crate` aliases, nested `use` trees, glob imports, and local module scopes before diagnostics or lint checks are emitted.

## Dependencies

- Auxiliary crates declared by directives: `aux-build:unused-cross-crate-import-aux-1.rs`, `aux-build:unused-cross-crate-import-aux-2.rs`.
- The source names external crates or built-in crates such as `unused_cross_crate_import_aux_1`, `unused_cross_crate_import_aux_2`.

## Integration Points

The report target integrates with Rust’s `tests/ui` compiletest harness as a passing UI test. The crate builds against auxiliary test crates before the primary compile step. Compiler subsystems touched include parsing/attribute handling, macro expansion when present, name resolution, type checking, lints, and diagnostic rendering.

## Risks

- Behavior is intentionally narrow: small edits can change the imports and name resolution regression signal or invalidate expected diagnostics.
- Import ordering, glob ambiguity, extern-prelude shadowing, and privacy are sensitive to resolver implementation details.

## Test and Build Signals

- Primary signal: compiletest should classify this as a passing UI test and compare any expected diagnostics/output for `sources/rust/tests/ui/imports/unused-cross-crate-import.rs`.
- Auxiliary build prerequisites: `aux-build:unused-cross-crate-import-aux-1.rs`, `aux-build:unused-cross-crate-import-aux-2.rs`.
- A successful run/check/build without stderr drift is the expected outcome.
