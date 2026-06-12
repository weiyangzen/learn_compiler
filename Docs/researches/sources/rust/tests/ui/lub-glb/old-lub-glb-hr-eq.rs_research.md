# Research: sources/rust/tests/ui/lub-glb/old-lub-glb-hr-eq.rs

## Purpose
Exercises least-upper-bound/greatest-lower-bound type inference behavior for higher-ranked binders or object types. Inline expectation comments mark the diagnostics that make the test meaningful. The filename topic is `old lub glb hr eq`, so the fixture should be read as a focused regression test rather than a reusable library module.

## Important APIs/Data Structures
functions `foo`, `foo_cast`, `main`. These items form the observable API/data surface for the UI harness and for any auxiliary crate consumers.

## Control Flow
`main` drives the test scenario by constructing the relevant expressions/items and triggering compile-time diagnostics or run-time assertions. Notable flow constructs include `match` expressions.

## Dependencies
only the standard prelude and compiler UI harness conventions visible in this file.

## Integration Points
Inline `//~` annotations bind diagnostics to specific spans in compiletest. It integrates with type inference relation code for LUB/GLB computation.

## Risks
Diagnostic wording or span changes can require expectation updates even when compiler behavior remains correct. Macro expansion spans and hygiene are part of the test surface, so refactors can move diagnostics.

## Test/Build Signals
inline diagnostics: ERROR=1.

## Source-Derived Notes
- Notable comments: Test that we give a note when the old LUB/GLB algorithm would have | succeeded but the new code (which requires equality) gives an | error. However, now that we handle subtyping correctly, we no.
- Macro calls present: `equivalent`.
