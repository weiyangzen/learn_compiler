# Research: sources/llvm-project/polly/include/polly/Canonicalization.h

## Purpose
Declares the new-pass-manager helper that builds LLVM canonicalization passes used to prepare functions for Polly analysis and optimization.

## Important APIs/data structures
Exports `polly::buildCanonicalicationPassesForNPM(llvm::ModulePassManager &, llvm::OptimizationLevel)`, returning an `llvm::FunctionPassManager`. It includes `llvm/Passes/PassBuilder.h`.

## Control flow
This header only declares the builder. The documented behavior is to schedule a set of LLVM optimization/canonicalization passes, partially copied from default optimization pipelines, into module/function pass managers.

## Dependencies
Depends on LLVM new pass manager types: `ModulePassManager`, `FunctionPassManager`, and `OptimizationLevel`.

## Integration points
Used where Polly registers or constructs preprocessing pipelines before SCoP detection and transformation.

## Risks
The function name contains `Canonicalication`, so callers must match the spelling. Pass selection quality affects Polly legality and profitability but is not visible in this declaration.

## Test/build signals
Compilation of Polly pass pipeline code validates the declaration. Functional signals come from Polly tests that require canonical IR before SCoP processing.
