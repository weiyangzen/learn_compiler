# Research: sources/rust/tests/ui/associated-type-bounds/return-type-notation/namespace-conflict.rs
## Purpose
This file is a associated type bounds UI test named `namespace conflict`. It exercises successful compilation/execution using a compact Rust test case rather than production library code.
Source comments/directives give additional context: `Use refinement here so we can observe `YesBar: Bar`.`; `If `T::test(..)` resolved to the GAT (erroneously), then this would be`; `an error since `<() as Foo>::bar` -- the associated type -- does not`; `implement `Bar`, but the return type of the method does.`.

## Important APIs/Data Structures
- Traits: `Foo`, `Bar`.
- ADTs: `NotBar`, `YesBar`.
- Implementations/projections: `impl Bar for YesBar`, `impl Foo for ()`.
- Functions: `test`, `call_path`, `call_bound`, `test`, `main`.
- Associated/type aliases: `test`, `test`, `of`.

## Control Flow
- `main` is the crate entry point and drives the test by instantiating the relevant types, calling trait methods, or forcing type checking.
- `impl` blocks connect concrete types to traits or inherent associated items, creating lookup and projection paths.

## Dependencies
- Requires unstable feature gates: `return_type_notation`.

## Integration Points
- The source is expected to compile cleanly under compiletest.
- The file feeds trait solving, projection normalization, associated item lookup, and diagnostic regression coverage.

## Risks
- Const evaluation and array-length use sites can expose ordering, overflow, or unevaluated-const regressions.
- Unstable feature gates mean the test may need updates when feature names, gates, or diagnostics evolve.

## Test/Build Signals
- Harness directives: `@ check-pass`.
- No inline error markers; pass/fail is determined by successful compilation or execution.

