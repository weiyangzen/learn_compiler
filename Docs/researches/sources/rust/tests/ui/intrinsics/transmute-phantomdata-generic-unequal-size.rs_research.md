# Research: sources/rust/tests/ui/intrinsics/transmute-phantomdata-generic-unequal-size.rs

## Purpose

`sources/rust/tests/ui/intrinsics/transmute-phantomdata-generic-unequal-size.rs` is a compile-fail UI test with inline diagnostics in the Rust compiler UI suite focused on compiler intrinsic typing, stability, and codegen contracts. Its purpose is to lock down parser, resolver, type-checker, lint, or diagnostic behavior for the scenario named by `transmute-phantomdata-generic-unequal-size.rs`.

## Important APIs and Data Structures

- Import/re-export forms under test: `std::mem`, `std::marker::PhantomData`.
- Named types and traits: `Bar`, `Foo`, `Error`.
- Functions and entry points include `foo`, `main`.

## Control Flow

Compilation starts from the crate root and, for run-pass tests, `main` executes the constructed expressions or assertions after name resolution and type checking succeed. Name resolution walks extern prelude entries, `extern crate` aliases, nested `use` trees, glob imports, and local module scopes before diagnostics or lint checks are emitted. The compile-fail path is anchored by 1 `ERROR` marker, which the UI harness compares against expected stderr output.

## Dependencies

- It depends on standard library paths and prelude behavior.

## Integration Points

The report target integrates with Rust’s `tests/ui` compiletest harness as a compile-fail UI test with inline diagnostics. Expected diagnostics are maintained in sibling stderr files such as `sources/rust/tests/ui/intrinsics/transmute-phantomdata-generic-unequal-size.stderr`. Compiler subsystems touched include parsing/attribute handling, macro expansion when present, name resolution, type checking, lints, and diagnostic rendering.

## Risks

- Behavior is intentionally narrow: small edits can change the compiler intrinsic typing, stability, and codegen contracts regression signal or invalidate expected diagnostics.
- Import ordering, glob ambiguity, extern-prelude shadowing, and privacy are sensitive to resolver implementation details.
- Diagnostic wording, span labels, and suggestions are part of the contract and may require stderr updates when compiler messages intentionally change.
- Unsafe or intrinsic examples may compile while still depending on strict type-size, ABI, stability, or const-eval rules.

## Test and Build Signals

- Primary signal: compiletest should classify this as a compile-fail UI test with inline diagnostics and compare any expected diagnostics/output for `sources/rust/tests/ui/intrinsics/transmute-phantomdata-generic-unequal-size.rs`.
- Inline diagnostic density: 1 `ERROR` marker.
