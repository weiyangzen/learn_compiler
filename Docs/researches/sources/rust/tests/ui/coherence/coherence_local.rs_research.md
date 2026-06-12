# Research: sources/rust/tests/ui/coherence/coherence_local.rs

## Purpose
This Rust UI test covers copy-like trait implementation legality and diagnostics. It is a compile-pass/run-pass regression fixture centered on `main`, `MyType` and primarily validates successful compilation or runtime assertions.

## Important APIs/Data Structures
- Functions and methods declared in the test: `main`.
- Local types, traits, aliases, or unions: `MyType`.
- Constants and statics: No named items in this category.
- Macro definitions: No named items in this category.
- Impl blocks under test: `lib::MyCopy for MyType`, `lib::MyCopy for &'a MyType`, `lib::MyCopy for &'a Box<MyType>`, `lib::MyCopy for Box<MyType>`, `lib::MyCopy for lib::MyFundamentalStruct<MyType>`, `lib::MyCopy for lib::MyFundamentalStruct<Box<MyType>>`.

## Control Flow
The file is mostly declarative: traits, types, and impl blocks create obligations, overlap candidates, or signature comparisons. Coherence and trait checking run over those declarations before `main` does anything meaningful.

## Dependencies
- Direct imports or extern crates: `coherence_copy_like_lib`.
- Path modules or module declarations: No explicit helper modules.
- Harness/compiler dependencies: Rust UI compiletest harness; compiletest `//@` directives; auxiliary crates: coherence_copy_like_lib.rs; rustc trait solving, coherence, orphan-check, and diagnostics machinery.

## Integration Points
This report belongs to the Rust `tests/ui` compiletest surface, so the file integrates through source annotations rather than a library API. Compiletest directives configure the mode and environment: `check-pass`, `aux-build:coherence_copy_like_lib.rs`. Auxiliary build integration depends on `coherence_copy_like_lib.rs`.

## Risks
compiletest directives are part of the behavior contract and can accidentally narrow or widen coverage; auxiliary crate changes can alter the visible cross-crate behavior under test; trait solver or orphan-rule changes may make impls overlap, stop overlapping, or report different primary obligations.

## Test/Build Signals
Compiletest directives: `check-pass`, `aux-build:coherence_copy_like_lib.rs`. Build signal: the test is expected to pass compiler checking/building without diagnostics.
