# Research: sources/rust/tests/ui/suggestions/call-on-unimplemented-fn-ptr.rs

## Purpose

`sources/rust/tests/ui/suggestions/call-on-unimplemented-fn-ptr.rs` is a Rust UI-test source file for diagnostic suggestion behavior. It acts as a compile-fail diagnostic test, key declarations include struct Foo, trait Bar, fn needs_bar and keeps the compiler behavior around `call-on-unimplemented-fn-ptr.rs` pinned to this small fixture rather than to a larger crate.

## Important APIs and Data Structures

- Struct declarations: `Foo`
- Trait declarations: `Bar`
- Fn declarations: `needs_bar`, `blah`, `main`
- Impl declarations: `Bar for Foo`
- Diagnostic anchors: 2 embedded expectation marker(s) document compile-time failures or suggestions.

## Control Flow

Execution enters `main`, which drives the assertions, diagnostic-triggering expressions, or compile-time constructs in the test. Expected-error annotations mark the exact expressions whose diagnostics are part of the test contract. Loops or iterator adapters provide repeated execution/type-checking of the same rule over several values.

## Dependencies

- No explicit imports or auxiliary crates are declared; the test relies on the prelude, core language items, and the compiletest harness.

## Integration Points

- Located under `tests/ui/suggestions`, so it is consumed by rustc compiletest as part of the UI suite for diagnostic suggestion behavior.
- The `//~` annotations integrate directly with stderr normalization and suggestion comparison.

## Risks

- Diagnostic wording and span placement are part of the contract, so seemingly harmless compiler message edits can require expectation updates.
- Suggestion tests are brittle around applicability, multipart suggestions, and macro/span hygiene.

## Test and Build Signals

- Expected mode: compile-fail diagnostic test.
- Expected diagnostics are embedded with `2` `//~` annotation(s), including `^ ERROR the trait bound 'fn() -> Foo: Bar' is not satisfied`, and `| HELP use parentheses to call this function pointer`.
