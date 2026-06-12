# Research: sources/rust/tests/ui/associated-inherent-types/dispatch-on-self-type-0.rs
## Purpose
This file is a inherent associated types UI test named `dispatch on self type 0`. It exercises successful compilation/execution using a compact Rust test case rather than production library code.
Source comments/directives give additional context: `Check that inherent associated types are dispatched on the concrete Self type.`; `Test if we use the correct `ParamEnv` when proving obligations.`.

## Important APIs/Data Structures
- ADTs: `Select`, `Choose`, `NonCopy`.
- Implementations/projections: `impl Select<u8>`, `impl Select<String>`, `impl Choose<T>`, `impl Choose<NonCopy>`.
- Functions: `main`, `parameterized`.
- Associated/type aliases: `Projection`, `Projection`, `Result`, `Result`.

## Control Flow
- `main` is the crate entry point and drives the test by instantiating the relevant types, calling trait methods, or forcing type checking.
- `impl` blocks connect concrete types to traits or inherent associated items, creating lookup and projection paths.

## Dependencies
- Requires unstable feature gates: `inherent_associated_types`.

## Integration Points
- The source is expected to compile cleanly under compiletest.
- The file feeds trait solving, projection normalization, associated item lookup, and diagnostic regression coverage.

## Risks
- Const evaluation and array-length use sites can expose ordering, overflow, or unevaluated-const regressions.
- Unstable feature gates mean the test may need updates when feature names, gates, or diagnostics evolve.

## Test/Build Signals
- Harness directives: `@ check-pass`.
- No inline error markers; pass/fail is determined by successful compilation or execution.

