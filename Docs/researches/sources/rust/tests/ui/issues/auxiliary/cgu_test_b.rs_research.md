# Research: sources/rust/tests/ui/issues/auxiliary/cgu_test_b.rs

## Purpose

`sources/rust/tests/ui/issues/auxiliary/cgu_test_b.rs` is a UI test source or auxiliary crate in the Rust compiler UI suite focused on regression coverage for a historical Rust issue. Its purpose is to lock down parser, resolver, type-checker, lint, or diagnostic behavior for the scenario named by `cgu_test_b.rs`.

## Important APIs and Data Structures

- External crate entries: `cgu_test`.
- Module declarations: `a`, `b`.
- Functions and entry points include `a`.

## Control Flow

The file is compiled as a crate root or auxiliary crate; rustc processes attributes, expands macros, builds modules/imports, and then type-checks the reachable items. Name resolution walks extern prelude entries, `extern crate` aliases, nested `use` trees, glob imports, and local module scopes before diagnostics or lint checks are emitted.

## Dependencies

- The source names external crates or built-in crates such as `cgu_test`.
- Compile flags affect the test: `compile-flags: -Ccodegen-units=2 --crate-type=lib`.

## Integration Points

The report target integrates with Rust’s `tests/ui` compiletest harness as a UI test source or auxiliary crate. Because it is under an `auxiliary` directory, other UI tests can build it first and link or import it via `aux-build` directives. Compiler subsystems touched include parsing/attribute handling, macro expansion when present, name resolution, type checking, lints, and diagnostic rendering.

## Risks

- Behavior is intentionally narrow: small edits can change the regression coverage for a historical Rust issue regression signal or invalidate expected diagnostics.

## Test and Build Signals

- Primary signal: compiletest should classify this as a UI test source or auxiliary crate and compare any expected diagnostics/output for `sources/rust/tests/ui/issues/auxiliary/cgu_test_b.rs`.
- Relevant compile flags: `compile-flags: -Ccodegen-units=2 --crate-type=lib`.
