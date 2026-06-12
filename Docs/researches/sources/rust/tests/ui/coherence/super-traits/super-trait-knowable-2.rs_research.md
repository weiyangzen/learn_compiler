# Research: sources/rust/tests/ui/coherence/super-traits/super-trait-knowable-2.rs

## Purpose
This Rust UI test covers supertrait knowability during coherence. It is a compile-pass/run-pass regression fixture centered on `main`, `TensorValue`, `TensorCompare`, `TensorOp`, `Tensor` and primarily validates successful compilation or runtime assertions.

## Important APIs/Data Structures
- Functions and methods declared in the test: `main`.
- Local types, traits, aliases, or unions: `TensorValue`, `TensorCompare`, `TensorOp`, `Tensor`, `Unmasked`.
- Constants and statics: No named items in this category.
- Macro definitions: No named items in this category.
- Impl blocks under test: `TensorCompare<T2> for Tensor`, `TensorCompare<T2> for T1 where T1: TensorOp<T2>, T1::Unmasked: Sized,`.

## Control Flow
The file is mostly declarative: traits, types, and impl blocks create obligations, overlap candidates, or signature comparisons. Coherence and trait checking run over those declarations before `main` does anything meaningful.

## Dependencies
- Direct imports or extern crates: No direct imports or extern crates.
- Path modules or module declarations: No explicit helper modules.
- Harness/compiler dependencies: Rust UI compiletest harness; compiletest `//@` directives; rustc trait solving, coherence, orphan-check, and diagnostics machinery.

## Integration Points
This report belongs to the Rust `tests/ui` compiletest surface, so the file integrates through source annotations rather than a library API. Compiletest directives configure the mode and environment: `check-pass`.

## Risks
compiletest directives are part of the behavior contract and can accidentally narrow or widen coverage; trait solver or orphan-rule changes may make impls overlap, stop overlapping, or report different primary obligations.

## Test/Build Signals
Compiletest directives: `check-pass`. Build signal: the test is expected to pass compiler checking/building without diagnostics.
