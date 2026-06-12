# Research: sources/rust/tests/ui/statics/static-generic-param-soundness.rs

## Purpose

`sources/rust/tests/ui/statics/static-generic-param-soundness.rs` is a Rust UI-test source file for static item semantics. It acts as a compile-fail diagnostic test, source note: ! Originally, inner statics in generic functions were generated only once, causing the same ! static to be shared across all generic instantiations. This created a soundness hole where, key declarations include static a, enum Bar, fn foo and keeps the compiler behavior around `static-generic-param-soundness.rs` pinned to this small fixture rather than to a larger crate.

## Important APIs and Data Structures

- Enum declarations: `Bar`
- Static declarations: `a`
- Fn declarations: `foo`, `main`
- Diagnostic anchors: 2 embedded expectation marker(s) document compile-time failures or suggestions.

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
- Expected diagnostics are embedded with `2` `//~` annotation(s), including `^ ERROR parameter 'T' is never used`, and `^ ERROR can't use generic parameters from outer item`.
