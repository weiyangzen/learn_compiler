# Research: sources/rust/tests/ui/associated-types/cache/project-fn-ret-contravariant.rs
## Purpose
This file is a associated types UI test named `project fn ret contravariant`. It exercises successful compilation/execution, diagnostic output, revision-specific behavior using a compact Rust test case rather than production library code.
Source comments/directives give additional context: `Test for projection cache. We should be able to project distinct`; `lifetimes from `foo` as we reinstantiate it multiple times, but not`; `if we do it just once. In this variant, the region `'a` is used in`; `an contravariant position, which affects the results.`.

## Important APIs/Data Structures
- Functions: `foo`, `bar`, `baz`, `baz`, `args`, `baz`, `transmute`, `main`.
- Associated/type aliases: `annotated`.
- Statics: `u32`, `u32`.

## Control Flow
- `main` is the crate entry point and drives the test by instantiating the relevant types, calling trait methods, or forcing type checking.

## Dependencies
- Requires unstable feature gates: `unboxed_closures`.

## Integration Points
- The test is compiled in multiple named revisions, so behavior is compared across configuration variants.
- The source is expected to compile cleanly under compiletest.
- The file feeds trait solving, projection normalization, associated item lookup, and diagnostic regression coverage.

## Risks
- Const evaluation and array-length use sites can expose ordering, overflow, or unevaluated-const regressions.
- Diagnostic wording and span placement are part of the test contract and can break the UI baseline even when semantics remain correct.
- Unstable feature gates mean the test may need updates when feature names, gates, or diagnostics evolve.

## Test/Build Signals
- Harness directives: `@ revisions: ok oneuse transmute krisskross`, `@[ok] check-pass`, `@[oneuse] check-pass`.
- No inline error markers; pass/fail is determined by successful compilation or execution.

