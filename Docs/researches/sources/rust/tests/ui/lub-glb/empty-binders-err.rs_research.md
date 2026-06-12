# Research: sources/rust/tests/ui/lub-glb/empty-binders-err.rs

## Purpose
Exercises least-upper-bound/greatest-lower-bound type inference behavior for higher-ranked binders or object types. Inline expectation comments mark the diagnostics that make the test meaningful. The filename topic is `empty binders err`, so the fixture should be read as a focused regression test rather than a reusable library module.

## Important APIs/Data Structures
functions `lt`, `lt_in_fn`, `lt_in_contra`, `covariance`, `contra_fn`, `contra_struct`, `main`; structs `Contra`. These items form the observable API/data surface for the UI harness and for any auxiliary crate consumers.

## Control Flow
`main` drives the test scenario by constructing the relevant expressions/items and triggering compile-time diagnostics or run-time assertions. Notable flow constructs include `match` expressions.

## Dependencies
only the standard prelude and compiler UI harness conventions visible in this file.

## Integration Points
Inline `//~` annotations bind diagnostics to specific spans in compiletest. It integrates with type inference relation code for LUB/GLB computation.

## Risks
Diagnostic wording or span changes can require expectation updates even when compiler behavior remains correct.

## Test/Build Signals
inline diagnostics: ERROR=4.

## Source-Derived Notes
- The file is intentionally compact; its path, attributes, and compiletest directives carry most of the test intent.
