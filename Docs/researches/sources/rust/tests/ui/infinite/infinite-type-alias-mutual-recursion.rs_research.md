# Research: sources/rust/tests/ui/infinite/infinite-type-alias-mutual-recursion.rs

## Purpose

`sources/rust/tests/ui/infinite/infinite-type-alias-mutual-recursion.rs` is a UI test source or auxiliary crate in the Rust compiler UI suite focused on recursive type, macro, or autoderef termination. Its purpose is to lock down parser, resolver, type-checker, lint, or diagnostic behavior for the scenario named by `infinite-type-alias-mutual-recursion.rs`.

## Important APIs and Data Structures

- Named types and traits: `X1`, `X2`, `X3`.
- Functions and entry points include `main`.

## Control Flow

Compilation starts from the crate root and, for run-pass tests, `main` executes the constructed expressions or assertions after name resolution and type checking succeed.

## Dependencies

- Dependencies are limited to rustc UI-test infrastructure and the Rust standard/prelude environment implied by the crate edition.

## Integration Points

The report target integrates with Rust’s `tests/ui` compiletest harness as a UI test source or auxiliary crate. Expected diagnostics are maintained in sibling stderr files such as `sources/rust/tests/ui/infinite/infinite-type-alias-mutual-recursion.feature_new.stderr`, `sources/rust/tests/ui/infinite/infinite-type-alias-mutual-recursion.gated.stderr`, `sources/rust/tests/ui/infinite/infinite-type-alias-mutual-recursion.gated_old.stderr`, plus 3 more. Compiler subsystems touched include parsing/attribute handling, macro expansion when present, name resolution, type checking, lints, and diagnostic rendering.

## Risks

- Behavior is intentionally narrow: small edits can change the recursive type, macro, or autoderef termination regression signal or invalidate expected diagnostics.

## Test and Build Signals

- Primary signal: compiletest should classify this as a UI test source or auxiliary crate and compare any expected diagnostics/output for `sources/rust/tests/ui/infinite/infinite-type-alias-mutual-recursion.rs`.
- Revision matrix: `revisions: feature_old gated_old feature_new gated_new`.
