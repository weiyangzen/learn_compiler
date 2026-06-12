# Research: sources/rust/tests/ui/statics/unsizing-wfcheck-issue-127299.rs

## Purpose

`sources/rust/tests/ui/statics/unsizing-wfcheck-issue-127299.rs` is a Rust UI-test source file for static item semantics. It acts as a compile-fail diagnostic test, source note: This ensures we don't ICE in situations like rust-lang/rust#127299., key declarations include static FOO, struct Lint, trait Qux, fn bar and keeps the compiler behavior around `unsizing-wfcheck-issue-127299.rs` pinned to this small fixture rather than to a larger crate.

## Important APIs and Data Structures

- Struct declarations: `Lint`
- Trait declarations: `Qux`
- Static declarations: `FOO`
- Fn declarations: `bar`, `main`
- Diagnostic anchors: 3 embedded expectation marker(s) document compile-time failures or suggestions.

## Control Flow

Execution enters `main`, which drives the assertions, diagnostic-triggering expressions, or compile-time constructs in the test. Expected-error annotations mark the exact expressions whose diagnostics are part of the test contract.

## Dependencies

- No explicit imports or auxiliary crates are declared; the test relies on the prelude, core language items, and the compiletest harness.

## Integration Points

- Located under `tests/ui/statics`, so it is consumed by rustc compiletest as part of the UI suite for static item semantics.
- The `//~` annotations integrate directly with stderr normalization and suggestion comparison.

## Risks

- Diagnostic wording and span placement are part of the contract, so seemingly harmless compiler message edits can require expectation updates.
- Threading behavior is timing- and scheduler-sensitive, so the test should avoid depending on precise wakeup order beyond the asserted contract.

## Test and Build Signals

- Expected mode: compile-fail diagnostic test.
- Expected diagnostics are embedded with `3` `//~` annotation(s), including `^ ERROR is not dyn compatible`, `^ ERROR cannot be shared between threads safely`, and `| ERROR is not dyn compatible`.
