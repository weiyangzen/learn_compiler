# Research: sources/rust/tests/ui/internal-lints/query_stability_incorrect.rs

## Purpose

`sources/rust/tests/ui/internal-lints/query_stability_incorrect.rs` is a compile-fail UI test with inline diagnostics in the Rust compiler UI suite focused on rustc internal lint coverage. Its purpose is to lock down parser, resolver, type-checker, lint, or diagnostic behavior for the scenario named by `query_stability_incorrect.rs`.

## Important APIs and Data Structures

- Named types and traits: `Foo`.
- Impl blocks exercise receiver, trait, or coherence resolution for `Foo`.
- Functions and entry points include `bar`, `main`.

## Control Flow

Compilation starts from the crate root and, for run-pass tests, `main` executes the constructed expressions or assertions after name resolution and type checking succeed. The compile-fail path is anchored by 2 `ERROR` markers, which the UI harness compares against expected stderr output.

## Dependencies

- Compile flags affect the test: `compile-flags: -Z unstable-options`.

## Integration Points

The report target integrates with Rust’s `tests/ui` compiletest harness as a compile-fail UI test with inline diagnostics. Expected diagnostics are maintained in sibling stderr files such as `sources/rust/tests/ui/internal-lints/query_stability_incorrect.stderr`. Compiler subsystems touched include parsing/attribute handling, macro expansion when present, name resolution, type checking, lints, and diagnostic rendering.

## Risks

- Behavior is intentionally narrow: small edits can change the rustc internal lint coverage regression signal or invalidate expected diagnostics.
- Diagnostic wording, span labels, and suggestions are part of the contract and may require stderr updates when compiler messages intentionally change.

## Test and Build Signals

- Primary signal: compiletest should classify this as a compile-fail UI test with inline diagnostics and compare any expected diagnostics/output for `sources/rust/tests/ui/internal-lints/query_stability_incorrect.rs`.
- Relevant compile flags: `compile-flags: -Z unstable-options`.
- Inline diagnostic density: 2 `ERROR` markers.
