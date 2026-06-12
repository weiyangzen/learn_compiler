# Research: sources/rust/tests/ui/suggestions/const-no-type.rs

## Purpose

`sources/rust/tests/ui/suggestions/const-no-type.rs` is a Rust UI-test source file for diagnostic suggestion behavior. It acts as a compile-fail diagnostic test, source note: In the cases below, the type is missing from the `const` and `static` items. Here, we test that we:, key declarations include static S2, const C2, fn main and keeps the compiler behavior around `const-no-type.rs` pinned to this small fixture rather than to a larger crate.

## Important APIs and Data Structures

- Static declarations: `S2`, `SM2`, `S`, `SM`
- Const declarations: `C2`, `C`, `D`
- Fn declarations: `main`
- Exercised APIs and mechanisms: mutable static.
- Diagnostic anchors: 11 embedded expectation marker(s) document compile-time failures or suggestions.

## Control Flow

Execution enters `main`, which drives the assertions, diagnostic-triggering expressions, or compile-time constructs in the test. Expected-error annotations mark the exact expressions whose diagnostics are part of the test contract. Loops or iterator adapters provide repeated execution/type-checking of the same rule over several values.

## Dependencies

- No explicit imports or auxiliary crates are declared; the test relies on the prelude, core language items, and the compiletest harness.

## Integration Points

- Located under `tests/ui/suggestions`, so it is consumed by rustc compiletest as part of the UI suite for diagnostic suggestion behavior.
- The `//~` annotations integrate directly with stderr normalization and suggestion comparison.

## Risks

- Diagnostic wording and span placement are part of the contract, so seemingly harmless compiler message edits can require expectation updates.
- The source deliberately touches unsafe or raw-memory behavior; changes must preserve whether undefined behavior is being rejected, linted, or only compiled.
- Suggestion tests are brittle around applicability, multipart suggestions, and macro/span hygiene.

## Test and Build Signals

- Expected mode: compile-fail diagnostic test.
- Expected diagnostics are embedded with `11` `//~` annotation(s), including `^ ERROR missing type for 'const' item`, `| HELP provide a type for the item`, `| SUGGESTION : <type>`, and `^ ERROR missing type for 'static' item`.
