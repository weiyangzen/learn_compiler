# Research: sources/rust/tests/ui/issues/auxiliary/issue-3136-a.rs

## Purpose

`sources/rust/tests/ui/issues/auxiliary/issue-3136-a.rs` is a compile-fail UI test with inline diagnostics in the Rust compiler UI suite focused on regression coverage for a historical Rust issue. Its purpose is to lock down parser, resolver, type-checker, lint, or diagnostic behavior for the scenario named by `issue-3136-a.rs`.

## Important APIs and Data Structures

- Named types and traits: `y`, `foo`, `x`.
- Impl blocks exercise receiver, trait, or coherence resolution for `x for y`.
- Functions and entry points include `use_x`, `new_foo`.

## Control Flow

The file is compiled as a crate root or auxiliary crate; rustc processes attributes, expands macros, builds modules/imports, and then type-checks the reachable items. The compile-fail path is anchored by 1 `ERROR` marker, which the UI harness compares against expected stderr output.

## Dependencies

- Dependencies are limited to rustc UI-test infrastructure and the Rust standard/prelude environment implied by the crate edition.

## Integration Points

The report target integrates with Rust’s `tests/ui` compiletest harness as a compile-fail UI test with inline diagnostics. Because it is under an `auxiliary` directory, other UI tests can build it first and link or import it via `aux-build` directives. Compiler subsystems touched include parsing/attribute handling, macro expansion when present, name resolution, type checking, lints, and diagnostic rendering.

## Risks

- Behavior is intentionally narrow: small edits can change the regression coverage for a historical Rust issue regression signal or invalidate expected diagnostics.
- Diagnostic wording, span labels, and suggestions are part of the contract and may require stderr updates when compiler messages intentionally change.

## Test and Build Signals

- Primary signal: compiletest should classify this as a compile-fail UI test with inline diagnostics and compare any expected diagnostics/output for `sources/rust/tests/ui/issues/auxiliary/issue-3136-a.rs`.
- Inline diagnostic density: 1 `ERROR` marker.
