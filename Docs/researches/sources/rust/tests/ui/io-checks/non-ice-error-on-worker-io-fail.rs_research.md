# Research: sources/rust/tests/ui/io-checks/non-ice-error-on-worker-io-fail.rs

## Purpose

`sources/rust/tests/ui/io-checks/non-ice-error-on-worker-io-fail.rs` is a UI test source or auxiliary crate in the Rust compiler UI suite focused on compiler test-runner IO behavior. Its purpose is to lock down parser, resolver, type-checker, lint, or diagnostic behavior for the scenario named by `non-ice-error-on-worker-io-fail.rs`.

## Important APIs and Data Structures

- The file is intentionally small and relies on Rust items, expressions, and inline diagnostics rather than reusable library APIs.

## Control Flow

The file is compiled as a crate root or auxiliary crate; rustc processes attributes, expands macros, builds modules/imports, and then type-checks the reachable items. The compile-fail path is anchored by 1 `ERROR` marker, which the UI harness compares against expected stderr output.

## Dependencies

- Compile flags affect the test: `compile-flags: -o ./does-not-exist/output`.

## Integration Points

The report target integrates with Rust’s `tests/ui` compiletest harness as a UI test source or auxiliary crate. Expected diagnostics are maintained in sibling stderr files such as `sources/rust/tests/ui/io-checks/non-ice-error-on-worker-io-fail.stderr`. Compiler subsystems touched include parsing/attribute handling, macro expansion when present, name resolution, type checking, lints, and diagnostic rendering.

## Risks

- Behavior is intentionally narrow: small edits can change the compiler test-runner IO behavior regression signal or invalidate expected diagnostics.
- Diagnostic wording, span labels, and suggestions are part of the contract and may require stderr updates when compiler messages intentionally change.

## Test and Build Signals

- Primary signal: compiletest should classify this as a UI test source or auxiliary crate and compare any expected diagnostics/output for `sources/rust/tests/ui/io-checks/non-ice-error-on-worker-io-fail.rs`.
- Relevant compile flags: `compile-flags: -o ./does-not-exist/output`.
- Inline diagnostic density: 1 `ERROR` marker.
