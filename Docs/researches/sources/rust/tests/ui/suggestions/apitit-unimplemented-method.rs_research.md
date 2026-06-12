# Research: sources/rust/tests/ui/suggestions/apitit-unimplemented-method.rs

## Purpose

`sources/rust/tests/ui/suggestions/apitit-unimplemented-method.rs` is a Rust UI-test source file for diagnostic suggestion behavior. It acts as a compile-fail diagnostic test, directives: aux-build:dep.rs, key declarations include struct Local, fn main and keeps the compiler behavior around `apitit-unimplemented-method.rs` pinned to this small fixture rather than to a larger crate.

## Important APIs and Data Structures

- Struct declarations: `Local`
- Fn declarations: `main`
- Impl declarations: `Trait for Local`
- Imported or linked items: `extern crate dep`, `use dep::*`
- Diagnostic anchors: 5 embedded expectation marker(s) document compile-time failures or suggestions.

## Control Flow

Execution enters `main`, which drives the assertions, diagnostic-triggering expressions, or compile-time constructs in the test. Expected-error annotations mark the exact expressions whose diagnostics are part of the test contract. Loops or iterator adapters provide repeated execution/type-checking of the same rule over several values.

## Dependencies

- Source-level dependencies: `extern crate dep`, `use dep::*`
- Compiletest auxiliary dependencies: `aux-build:dep.rs`

## Integration Points

- Located under `tests/ui/suggestions`, so it is consumed by rustc compiletest as part of the UI suite for diagnostic suggestion behavior.
- It depends on auxiliary build products listed in the directives, making crate naming and build order part of the fixture.
- The `//~` annotations integrate directly with stderr normalization and suggestion comparison.

## Risks

- Diagnostic wording and span placement are part of the contract, so seemingly harmless compiler message edits can require expectation updates.
- Cross-crate fixtures must keep crate names, exported items, and compile modes synchronized with the primary test.
- Suggestion tests are brittle around applicability, multipart suggestions, and macro/span hygiene.

## Test and Build Signals

- Compiletest directives: aux-build:dep.rs
- Expected mode: compile-fail diagnostic test.
- Expected diagnostics are embedded with `5` `//~` annotation(s), including `^ ERROR not all trait items implemented`, `| HELP implement the missing item: 'fn foo(_: impl Sized) { todo!() }'`, `| HELP implement the missing item: 'fn bar<T>(_: impl Sized) where Foo<T>: MetaSized { todo!() }'`, and `| HELP implement the missing item: 'fn baz<const N: usize>() { todo!() }'`.
