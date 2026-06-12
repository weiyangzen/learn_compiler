# Research: sources/rust/tests/ui/structs/structure-constructor-type-mismatch.rs

## Purpose

`sources/rust/tests/ui/structs/structure-constructor-type-mismatch.rs` is a Rust UI-test source file for struct language behavior. It acts as a compile-fail diagnostic test, directives: dont-require-annotations: NOTE, key declarations include struct Point, fn main and keeps the compiler behavior around `structure-constructor-type-mismatch.rs` pinned to this small fixture rather than to a larger crate.

## Important APIs and Data Structures

- Struct declarations: `Point`, `Pair`
- Type declarations: `PointF`, `PairF`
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

- Compiletest directives: dont-require-annotations: NOTE
- Expected mode: compile-fail diagnostic test.
- Expected diagnostics are embedded with `4` `//~` annotation(s), including `^ ERROR mismatched types`, `| NOTE expected 'f32', found integer`, `ERROR type alias takes 0 generic arguments but 1 generic argument`, and `ERROR mismatched types`.
