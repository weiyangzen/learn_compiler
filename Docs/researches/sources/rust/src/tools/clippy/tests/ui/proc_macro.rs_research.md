# Research: sources/rust/src/tools/clippy/tests/ui/proc_macro.rs
## Purpose
- This source is a focused procedural macro crate fixture coverage. It is part of the Clippy UI-test corpus and encodes both lint-triggering examples and non-triggering boundary cases in normal Rust source form.
- Representative expectations: line 10 expects `ERROR` near `let _x = 3.14;`.

## Important APIs/Data Structures
- Imports and external crates: `extern crate proc_macro`, `use proc_macro::TokenStream`.
- Defined functions, types, constants, or macros include `f`, `mybangmacro`, `myderive`, `myattribute`.
- Important APIs and operations exercised include `f`, `mybangmacro`, `proc_macro_derive`, `myderive`, `myattribute`.

## Control Flow
- Top-level flow is organized around ``f`, `mybangmacro`, `myderive`, `myattribute`` plus `main` or compile-only entry points.
- Expected diagnostics are anchored with `//~` markers immediately after or near the expressions under test.

## Dependencies
- Rust dependencies are visible through imports: `extern crate proc_macro`, `use proc_macro::TokenStream`.

## Integration Points
- Integrated through Clippy compiletest UI discovery by its path under `src/tools/clippy/tests/ui`.
- External surface in this file is limited to `extern crate proc_macro`, `use proc_macro::TokenStream`.

## Risks
- Macro expansion spans are part of the fixture; moving code across expansion boundaries may create or suppress diagnostics.

## Test/Build Signals
- Contains 1 `//~` expectation marker(s) for `ERROR`.
- A meaningful verification run would execute the Clippy UI test for this source and compare generated stderr/fix output against checked expectations.

