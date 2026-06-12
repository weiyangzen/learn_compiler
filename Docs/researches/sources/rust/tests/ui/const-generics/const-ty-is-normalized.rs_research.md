# Research: sources/rust/tests/ui/const-generics/const-ty-is-normalized.rs

## Purpose
This Rust UI test covers const generics type checking, inference, and diagnostics. It is a build-pass regression fixture centered on `to_matrix`, `new`, `Walk`, `Matrix` and primarily validates successful compilation or runtime assertions.

## Important APIs/Data Structures
- Functions and methods declared in the test: `to_matrix`, `new`.
- Local types, traits, aliases, or unions: `Walk`, `Matrix`.
- Constants and statics: `N_ISLANDS`, `EMPTY_MATRIX`, `BRIDGE_MATRIX`.
- Macro definitions: No named items in this category.
- Impl blocks under test: `Walk<0, BRIDGE_MATRIX>`.

## Control Flow
The test declares const-parameterized items, associated constants, arrays, trait impls, or calls that force type checking to evaluate const argument ordering, equality, well-formedness, inference, or structural-match rules.

## Dependencies
- Direct imports or extern crates: No direct imports or extern crates.
- Path modules or module declarations: No explicit helper modules.
- Harness/compiler dependencies: Rust UI compiletest harness; compiletest `//@` directives; nightly feature gates: adt_const_params; rustc const generics, trait solver, and const-evaluation/type-checking machinery.

## Integration Points
This report belongs to the Rust `tests/ui` compiletest surface, so the file integrates through source annotations rather than a library API. Compiletest directives configure the mode and environment: `compile-flags: -Cdebuginfo=2 --crate-type=lib`, `build-pass`. Rustc invocation integration is visible through `compile-flags: -Cdebuginfo=2 --crate-type=lib`.

## Risks
compiletest directives are part of the behavior contract and can accidentally narrow or widen coverage; const-evaluation, structural-match, and generic-argument normalization changes can alter both acceptance and diagnostics.

## Test/Build Signals
Compiletest directives: `compile-flags: -Cdebuginfo=2 --crate-type=lib`, `build-pass`. Feature gates: `adt_const_params`. Rustc/environment flags: `compile-flags: -Cdebuginfo=2 --crate-type=lib`. Build signal: the test is expected to pass compiler checking/building without diagnostics.
