# Research: sources/rust/tests/ui/structs/struct-path-self.rs

## Purpose

`sources/rust/tests/ui/structs/struct-path-self.rs` is a Rust UI-test source file for struct language behavior. It acts as a compile-fail diagnostic test, key declarations include struct S, trait Tr, fn f and keeps the compiler behavior around `struct-path-self.rs` pinned to this small fixture rather than to a larger crate.

## Important APIs and Data Structures

- Struct declarations: `S`
- Trait declarations: `Tr`
- Fn declarations: `f`, `g`, `main`
- Impl declarations: `Tr for S`, `S`
- Diagnostic anchors: 3 embedded expectation marker(s) document compile-time failures or suggestions.

## Control Flow

Execution enters `main`, which drives the assertions, diagnostic-triggering expressions, or compile-time constructs in the test. Expected-error annotations mark the exact expressions whose diagnostics are part of the test contract. Pattern matching branches are used to exercise enum/struct destructuring and move/borrow behavior. Loops or iterator adapters provide repeated execution/type-checking of the same rule over several values.

## Dependencies

- No explicit imports or auxiliary crates are declared; the test relies on the prelude, core language items, and the compiletest harness.

## Integration Points

- Located under `tests/ui/structs`, so it is consumed by rustc compiletest as part of the UI suite for struct language behavior.
- The `//~` annotations integrate directly with stderr normalization and suggestion comparison.

## Risks

- Diagnostic wording and span placement are part of the contract, so seemingly harmless compiler message edits can require expectation updates.

## Test and Build Signals

- Expected mode: compile-fail diagnostic test.
- Expected diagnostics are embedded with `3` `//~` annotation(s), including `^ ERROR expected struct, variant or union type, found type parameter`, `| ERROR type arguments are not allowed on self type`, and `ERROR type arguments are not allowed on self type`.
