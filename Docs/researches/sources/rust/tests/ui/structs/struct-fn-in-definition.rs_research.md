# Research: sources/rust/tests/ui/structs/struct-fn-in-definition.rs

## Purpose

`sources/rust/tests/ui/structs/struct-fn-in-definition.rs` is a Rust UI-test source file for struct language behavior. It acts as a compile-fail diagnostic test, source note: It might be intuitive for a user coming from languages like Java to declare a method directly in a struct's definition. Make sure, key declarations include struct S, enum E, fn foo and keeps the compiler behavior around `struct-fn-in-definition.rs` pinned to this small fixture rather than to a larger crate.

## Important APIs and Data Structures

- Struct declarations: `S`
- Enum declarations: `E`
- Union declarations: `U`
- Fn declarations: `foo`, `main`
- Diagnostic anchors: 6 embedded expectation marker(s) document compile-time failures or suggestions.

## Control Flow

Execution enters `main`, which drives the assertions, diagnostic-triggering expressions, or compile-time constructs in the test. Expected-error annotations mark the exact expressions whose diagnostics are part of the test contract. Loops or iterator adapters provide repeated execution/type-checking of the same rule over several values.

## Dependencies

- No explicit imports or auxiliary crates are declared; the test relies on the prelude, core language items, and the compiletest harness.

## Integration Points

- Located under `tests/ui/structs`, so it is consumed by rustc compiletest as part of the UI suite for struct language behavior.
- The `//~` annotations integrate directly with stderr normalization and suggestion comparison.

## Risks

- Diagnostic wording and span placement are part of the contract, so seemingly harmless compiler message edits can require expectation updates.

## Test and Build Signals

- Expected mode: compile-fail diagnostic test.
- Expected diagnostics are embedded with `6` `//~` annotation(s), including `^ ERROR functions are not allowed in struct definitions`, `| HELP unlike in C++, Java, and C#, functions are declared in 'impl' blocks`, `| HELP see https://doc.rust-lang.org/book/ch05-03-method-syntax.html for more information`, and `^ ERROR functions are not allowed in union definitions`.
