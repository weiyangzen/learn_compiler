# Research: sources/rust/tests/ui/structs/suggest-replacing-field-when-specifying-same-type.rs

## Purpose

`sources/rust/tests/ui/structs/suggest-replacing-field-when-specifying-same-type.rs` is a Rust UI-test source file for struct language behavior. It acts as a compile-fail diagnostic test, key declarations include enum Foo, fn main and keeps the compiler behavior around `suggest-replacing-field-when-specifying-same-type.rs` pinned to this small fixture rather than to a larger crate.

## Important APIs and Data Structures

- Enum declarations: `Foo`
- Fn declarations: `main`
- Diagnostic anchors: 4 embedded expectation marker(s) document compile-time failures or suggestions.

## Control Flow

Execution enters `main`, which drives the assertions, diagnostic-triggering expressions, or compile-time constructs in the test. Expected-error annotations mark the exact expressions whose diagnostics are part of the test contract. Pattern matching branches are used to exercise enum/struct destructuring and move/borrow behavior.

## Dependencies

- No explicit imports or auxiliary crates are declared; the test relies on the prelude, core language items, and the compiletest harness.

## Integration Points

- Located under `tests/ui/structs`, so it is consumed by rustc compiletest as part of the UI suite for struct language behavior.
- The `//~` annotations integrate directly with stderr normalization and suggestion comparison.

## Risks

- Diagnostic wording and span placement are part of the contract, so seemingly harmless compiler message edits can require expectation updates.

## Test and Build Signals

- Expected mode: compile-fail diagnostic test.
- Expected diagnostics are embedded with `4` `//~` annotation(s), including `^ ERROR variant 'Foo::Bar' does not have a field named 'aa' [E0026]`, `| ERROR pattern does not mention field 'b' [E0027]`, `^ ERROR variant 'Foo::Baz' does not have a field named 'bb' [E0026]`, and `| ERROR pattern does not mention field 'a' [E0027]`.
