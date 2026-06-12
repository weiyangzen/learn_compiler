# Research: sources/rust/src/tools/miri/tests/fail/match/single_variant_uninit.rs

## Purpose
This failing test exercises Miri handling of pattern matching and layout validity for uninhabited or partially initialized variants. Source comments describe: Ideally, this would be UB regardless of #[non_exhaustive]. For now,; at least the semantics don't depend on the crate you're in.. The expected diagnostic centers on memory is uninitialized. Key exercised mechanisms include unsafe, MaybeUninit, and repr.

## Important APIs/data structures
Declared items: `fn main()`, `type Exhaustive`, and `type NonExhaustive`. Important exercised APIs/constructs: `unsafe`, `MaybeUninit`, and `repr`.

## Control flow
Execution enters `main` and drives the smallest sequence needed to reach the annotated behavior. Notable calls/macros in that path include `repr`, `MaybeUninit::uninit`, `MaybeUninit::new`, and `cast`. Unsafe blocks or declarations are part of the control path, which is expected for a Miri UB/regression fixture. The `//~ ERROR` annotation marks the operation where the harness expects interpretation to stop.

## Dependencies
Imports/modules: `use std::mem::MaybeUninit`. Crate/item attributes include `allow(dead_code)`, `allow(unreachable_patterns)`, `repr(u8)`, and `non_exhaustive`. Semantic dependencies include `unsafe`, `MaybeUninit`, and `repr`.

## Integration points
Miri compiletest fail harness and stderr pattern matching, and inline `//~ ERROR` annotations that bind source locations to diagnostics.

## Risks
Match lowering and inhabitedness analysis can change where validity is checked, affecting whether the test fails during construction, discriminant read, or branch execution. The reportable failure is tied to the annotated diagnostic text; wording churn can require blessed-output updates even when behavior remains correct. Because the test intentionally uses low-level operations, simplification by the compiler or library changes can hide the intended invalid access.

## Test/build signals
Expected signal: Miri should reject this test and match the inline diagnostic annotations. Annotated failures include `ERROR: memory is uninitialized`. No extra compiletest directives are present, so default Miri test configuration is the main build signal.
