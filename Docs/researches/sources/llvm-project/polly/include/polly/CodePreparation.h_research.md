# Research: sources/llvm-project/polly/include/polly/CodePreparation.h

## Purpose
Declares Polly's code-preparation pass entry point for preparing a function for polyhedral code generation.

## Important APIs/data structures
Exports `polly::runCodePreparation(llvm::Function &, llvm::DominatorTree *, llvm::LoopInfo *, llvm::RegionInfo *)`, returning a `bool` to signal whether the function changed.

## Control flow
This header only declares the pass helper. The implementation is expected to transform a function using optional analysis pointers for dominance, loops, and regions.

## Dependencies
Uses forward declarations for LLVM `Function`, `DominatorTree`, `LoopInfo`, and `RegionInfo`.

## Integration points
Runs before SCoP code generation or analysis paths that need IR normalized for Polly's assumptions.

## Risks
Null analysis pointers are allowed by the signature, so implementation and callers must coordinate which analyses are required. Any IR changes must keep analyses updated or invalidated.

## Test/build signals
Validated by build consumers and Polly tests where code preparation enables later SCoP detection/codegen.
