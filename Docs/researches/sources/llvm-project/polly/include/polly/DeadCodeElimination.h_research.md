# Research: sources/llvm-project/polly/include/polly/DeadCodeElimination.h

## Purpose
Declares Polly's SCoP-level dead-code elimination entry point for eliminating dead iterations.

## Important APIs/data structures
Exports `polly::runDeadCodeElim(Scop &, DependenceAnalysis::Result &)`, returning a boolean change indicator. Includes `polly/DependenceInfo.h`.

## Control flow
The declaration indicates that dead iteration elimination uses both the SCoP and dependence-analysis result. Implementation details are outside this file.

## Dependencies
Depends on Polly `Scop` and `DependenceAnalysis::Result`.

## Integration points
Used in Polly optimization pipelines after dependence analysis has been computed.

## Risks
Correctness depends on precise dependences; removing iterations with hidden side effects or incomplete dependences would miscompile.

## Test/build signals
Validated by Polly dead-code-elimination regression tests and pass pipeline builds that include this header.
