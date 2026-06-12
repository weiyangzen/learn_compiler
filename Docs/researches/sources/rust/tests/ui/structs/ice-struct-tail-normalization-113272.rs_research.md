# Research: sources/rust/tests/ui/structs/ice-struct-tail-normalization-113272.rs

## Purpose

`sources/rust/tests/ui/structs/ice-struct-tail-normalization-113272.rs` is a Rust UI-test source file for struct language behavior. It acts as a compile-fail diagnostic test, key declarations include struct Other, trait Trait, fn main and keeps the compiler behavior around `ice-struct-tail-normalization-113272.rs` pinned to this small fixture rather than to a larger crate.

## Important APIs and Data Structures

- Struct declarations: `Other`
- Trait declarations: `Trait`
- Type declarations: `RefTarget`
- Fn declarations: `main`
- Impl declarations: `Trait for () where Missing: Trait`
- Diagnostic anchors: 3 embedded expectation marker(s) document compile-time failures or suggestions.

## Control Flow

Execution enters `main`, which drives the assertions, diagnostic-triggering expressions, or compile-time constructs in the test. Expected-error annotations mark the exact expressions whose diagnostics are part of the test contract. Loops or iterator adapters provide repeated execution/type-checking of the same rule over several values. Unsafe blocks or items deliberately enter raw-pointer, mutable-static, FFI, or unchecked-operation territory.

## Dependencies

- No explicit imports or auxiliary crates are declared; the test relies on the prelude, core language items, and the compiletest harness.

## Integration Points

- Located under `tests/ui/structs`, so it is consumed by rustc compiletest as part of the UI suite for struct language behavior.
- The `//~` annotations integrate directly with stderr normalization and suggestion comparison.

## Risks

- Diagnostic wording and span placement are part of the contract, so seemingly harmless compiler message edits can require expectation updates.
- The source deliberately touches unsafe or raw-memory behavior; changes must preserve whether undefined behavior is being rejected, linted, or only compiled.

## Test and Build Signals

- Expected mode: compile-fail diagnostic test.
- Expected diagnostics are embedded with `3` `//~` annotation(s), including `^ ERROR cannot find type 'Missing' in this scope`, `| ERROR not all trait items implemented, missing: 'RefTarget'`, and `^ ERROR cannot transmute between types of different sizes, or dependently-sized types`.
