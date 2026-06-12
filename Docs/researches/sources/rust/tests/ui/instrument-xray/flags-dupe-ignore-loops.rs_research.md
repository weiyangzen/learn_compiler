# Research: sources/rust/tests/ui/instrument-xray/flags-dupe-ignore-loops.rs

## Purpose

`sources/rust/tests/ui/instrument-xray/flags-dupe-ignore-loops.rs` is a UI test source or auxiliary crate in the Rust compiler UI suite focused on XRay instrumentation flag validation. Its purpose is to lock down parser, resolver, type-checker, lint, or diagnostic behavior for the scenario named by `flags-dupe-ignore-loops.rs`.

## Important APIs and Data Structures

- Functions and entry points include `main`.

## Control Flow

Compilation starts from the crate root and, for run-pass tests, `main` executes the constructed expressions or assertions after name resolution and type checking succeed. The compile-fail path is anchored by 1 `ERROR` marker, which the UI harness compares against expected stderr output.

## Dependencies

- Compile flags affect the test: `compile-flags: -Z instrument-xray=ignore-loops,ignore-loops`.

## Integration Points

The report target integrates with Rust’s `tests/ui` compiletest harness as a UI test source or auxiliary crate. Expected diagnostics are maintained in sibling stderr files such as `sources/rust/tests/ui/instrument-xray/flags-dupe-ignore-loops.stderr`. Compiler subsystems touched include parsing/attribute handling, macro expansion when present, name resolution, type checking, lints, and diagnostic rendering.

## Risks

- Behavior is intentionally narrow: small edits can change the XRay instrumentation flag validation regression signal or invalidate expected diagnostics.
- Diagnostic wording, span labels, and suggestions are part of the contract and may require stderr updates when compiler messages intentionally change.

## Test and Build Signals

- Primary signal: compiletest should classify this as a UI test source or auxiliary crate and compare any expected diagnostics/output for `sources/rust/tests/ui/instrument-xray/flags-dupe-ignore-loops.rs`.
- Relevant compile flags: `compile-flags: -Z instrument-xray=ignore-loops,ignore-loops`.
- Inline diagnostic density: 1 `ERROR` marker.
