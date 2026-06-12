# Research: sources/llvm-project/polly/include/polly/DeLICM.h

## Purpose
Declares Polly's DeLICM pass interface, which reverses LICM/PRE scalar-register effects at SCoP level by mapping scalar dependencies back to array elements.

## Important APIs/data structures
Exports `isConflicting(...)` for lifetime-conflict checks and `runDeLICM(Scop &)`. `isConflicting` takes ISL union sets/maps for existing and proposed occupied/unused/known/write lifetimes plus optional diagnostic stream and indentation.

## Control flow
This header only declares the algorithms. The conflict helper compares existing and proposed lifetimes/writes to decide whether a transformation is legal, while `runDeLICM` applies the pass to a SCoP.

## Dependencies
Depends on ISL no-exceptions C++ wrappers, LLVM `raw_ostream`, and Polly `Scop`.

## Integration points
Used in Polly transformation pipelines and unit tests that need direct conflict-check access.

## Risks
ISL set/map semantics are central; mismatched spaces or incomplete lifetime modeling can cause illegal scalar-to-memory remapping. Optional diagnostics must not affect results.

## Test/build signals
Validated by DeLICM unit/regression tests and successful compilation of pass pipeline users.
