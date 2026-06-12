# Research: sources/rust/tests/ui/imports/extern-crate-no-prefer-dynamic.rs

## Purpose

`sources/rust/tests/ui/imports/extern-crate-no-prefer-dynamic.rs` is a passing UI test in the Rust compiler UI suite focused on imports and name resolution. Its purpose is to lock down parser, resolver, type-checker, lint, or diagnostic behavior for the scenario named by `extern-crate-no-prefer-dynamic.rs`.

## Important APIs and Data Structures

- External crate entries: `extern_crate_no_prefer_dynamic_aux_1`, `extern_crate_no_prefer_dynamic_aux_2`.
- Functions and entry points include `main`.

## Control Flow

Compilation starts from the crate root and, for run-pass tests, `main` executes the constructed expressions or assertions after name resolution and type checking succeed. Name resolution walks extern prelude entries, `extern crate` aliases, nested `use` trees, glob imports, and local module scopes before diagnostics or lint checks are emitted.

## Dependencies

- Auxiliary crates declared by directives: `aux-build:extern-crate-no-prefer-dynamic-aux-1.rs`, `aux-build:extern-crate-no-prefer-dynamic-aux-2.rs`.
- The source names external crates or built-in crates such as `extern_crate_no_prefer_dynamic_aux_1`, `extern_crate_no_prefer_dynamic_aux_2`.

## Integration Points

The report target integrates with Rust’s `tests/ui` compiletest harness as a passing UI test. The crate builds against auxiliary test crates before the primary compile step. Compiler subsystems touched include parsing/attribute handling, macro expansion when present, name resolution, type checking, lints, and diagnostic rendering.

## Risks

- Behavior is intentionally narrow: small edits can change the imports and name resolution regression signal or invalidate expected diagnostics.
- Import ordering, glob ambiguity, extern-prelude shadowing, and privacy are sensitive to resolver implementation details.

## Test and Build Signals

- Primary signal: compiletest should classify this as a passing UI test and compare any expected diagnostics/output for `sources/rust/tests/ui/imports/extern-crate-no-prefer-dynamic.rs`.
- Auxiliary build prerequisites: `aux-build:extern-crate-no-prefer-dynamic-aux-1.rs`, `aux-build:extern-crate-no-prefer-dynamic-aux-2.rs`.
- A successful run/check/build without stderr drift is the expected outcome.
