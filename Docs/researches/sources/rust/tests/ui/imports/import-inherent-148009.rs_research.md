# Research: sources/rust/tests/ui/imports/import-inherent-148009.rs

## Purpose

`sources/rust/tests/ui/imports/import-inherent-148009.rs` is a compile-fail UI test with inline diagnostics in the Rust compiler UI suite focused on imports and name resolution. Its purpose is to lock down parser, resolver, type-checker, lint, or diagnostic behavior for the scenario named by `import-inherent-148009.rs`.

## Important APIs and Data Structures

- Import/re-export forms under test: `self::TestStruct::{C1, m1}`, `self::TestUnion::{C2, m2}`, `self::TestEnum::{C3, m3}`, `self::TestForeignTy::{C4, m4}`.
- Named types and traits: `TestStruct`, `TestEnum`, `TestForeignTy`.
- Impl blocks exercise receiver, trait, or coherence resolution for `TestStruct`, `TestUnion`, `TestEnum`, `TestForeignTy`.
- Functions and entry points include `m1`, `m2`, `m3`, `m4`, `main`.
- Constants/statics include `C1`, `C2`, `C3`, `C4`.

## Control Flow

Compilation starts from the crate root and, for run-pass tests, `main` executes the constructed expressions or assertions after name resolution and type checking succeed. Name resolution walks extern prelude entries, `extern crate` aliases, nested `use` trees, glob imports, and local module scopes before diagnostics or lint checks are emitted. The compile-fail path is anchored by 4 `ERROR` markers, 9 `NOTE` markers, which the UI harness compares against expected stderr output.

## Dependencies

- Dependencies are limited to rustc UI-test infrastructure and the Rust standard/prelude environment implied by the crate edition.

## Integration Points

The report target integrates with Rust’s `tests/ui` compiletest harness as a compile-fail UI test with inline diagnostics. Expected diagnostics are maintained in sibling stderr files such as `sources/rust/tests/ui/imports/import-inherent-148009.stderr`. Compiler subsystems touched include parsing/attribute handling, macro expansion when present, name resolution, type checking, lints, and diagnostic rendering.

## Risks

- Behavior is intentionally narrow: small edits can change the imports and name resolution regression signal or invalidate expected diagnostics.
- Import ordering, glob ambiguity, extern-prelude shadowing, and privacy are sensitive to resolver implementation details.
- Diagnostic wording, span labels, and suggestions are part of the contract and may require stderr updates when compiler messages intentionally change.

## Test and Build Signals

- Primary signal: compiletest should classify this as a compile-fail UI test with inline diagnostics and compare any expected diagnostics/output for `sources/rust/tests/ui/imports/import-inherent-148009.rs`.
- Inline diagnostic density: 4 `ERROR` markers, 9 `NOTE` markers.
