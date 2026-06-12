# Research: sources/rust/tests/ui/coherence/coherence-wasm-bindgen.rs

## Purpose
This Rust UI test covers trait implementation coherence and overlap diagnostics. It is a diagnostic regression fixture centered on `some_method`, `main`, `IntoWasmAbi`, `FromWasmAbi`, `RefFromWasmAbi`, `ReturnWasmAbi` and expects warnings such as `the behavior may change in a future release`.

## Important APIs/Data Structures
- Functions and methods declared in the test: `some_method`, `main`.
- Local types, traits, aliases, or unions: `IntoWasmAbi`, `FromWasmAbi`, `RefFromWasmAbi`, `ReturnWasmAbi`.
- Constants and statics: No named items in this category.
- Macro definitions: No named items in this category.
- Impl blocks under test: `IntoWasmAbi for &'a (dyn Fn(A) -> R + 'b) where A: FromWasmAbi, R: ReturnWasmAbi,`, `IntoWasmAbi for &'a (dyn for<'x> Fn(&'x A) -> R + 'b) where A: RefFromWasmAbi, R: ReturnWasmAbi,`.

## Control Flow
The file is mostly declarative: traits, types, and impl blocks create obligations, overlap candidates, or signature comparisons. Coherence and trait checking run over those declarations before `main` does anything meaningful.

## Dependencies
- Direct imports or extern crates: No direct imports or extern crates.
- Path modules or module declarations: No explicit helper modules.
- Harness/compiler dependencies: Rust UI compiletest harness; expected diagnostic annotations in `//~` comments; rustc trait solving, coherence, orphan-check, and diagnostics machinery.

## Integration Points
This report belongs to the Rust `tests/ui` compiletest surface, so the file integrates through source annotations rather than a library API.

## Risks
lint level or warning wording drift can change expected output; trait solver or orphan-rule changes may make impls overlap, stop overlapping, or report different primary obligations.

## Test/Build Signals
Compiletest directives: none; the default UI compile mode applies. Expected warnings: 1 unique diagnostic tokens, including `the behavior may change in a future release`.
