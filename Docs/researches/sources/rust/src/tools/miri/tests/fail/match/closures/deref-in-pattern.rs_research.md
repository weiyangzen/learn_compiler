# Research: sources/rust/src/tools/miri/tests/fail/match/closures/deref-in-pattern.rs

## Purpose
This failing test exercises Miri handling of pattern matching and layout validity for uninhabited or partially initialized variants. Source comments describe: This test serves to document the change in semantics introduced by; rust-lang/rust#138961.. The expected diagnostic centers on v  encountered a dangling reference. Key exercised mechanisms include unsafe.

## Important APIs/data structures
Declared items: `fn main()`. Important exercised APIs/constructs: `unsafe`.

## Control flow
Execution enters `main` and drives the smallest sequence needed to reach the annotated behavior. Unsafe blocks or declarations are part of the control path, which is expected for a Miri UB/regression fixture. The `//~ ERROR` annotation marks the operation where the harness expects interpretation to stop.

## Dependencies
Imports/modules: none beyond the Rust prelude and items declared in the file. Semantic dependencies include `unsafe`.

## Integration points
Miri compiletest fail harness and stderr pattern matching, and inline `//~ ERROR` annotations that bind source locations to diagnostics.

## Risks
Match lowering and inhabitedness analysis can change where validity is checked, affecting whether the test fails during construction, discriminant read, or branch execution. The reportable failure is tied to the annotated diagnostic text; wording churn can require blessed-output updates even when behavior remains correct. Because the test intentionally uses low-level operations, simplification by the compiler or library changes can hide the intended invalid access.

## Test/build signals
Expected signal: Miri should reject this test and match the inline diagnostic annotations. Annotated failures include `v ERROR: encountered a dangling reference`. No extra compiletest directives are present, so default Miri test configuration is the main build signal.
