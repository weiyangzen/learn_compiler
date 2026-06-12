# Research: sources/llvm-project/polly/include/polly/CodeGen/CodeGeneration.h

## Purpose
Declares the top-level Polly code-generation entry points and global codegen options.

## Important APIs/data structures
Defines `VectorizerChoice` with `VECTORIZER_NONE` and `VECTORIZER_STRIPMINE`, declares `PollyVectorizerChoice`, `PerfMonitoring`, `markBlockUnreachable`, and `runCodeGeneration(Scop &, llvm::RegionInfo &, IslAstInfo &)`.

## Control flow
This header only declares behavior. `runCodeGeneration` is the main pipeline hook that consumes a SCoP, region info, and generated ISL AST info to produce optimized LLVM IR. `markBlockUnreachable` inserts unreachable terminators into selected blocks.

## Dependencies
Depends on `polly/CodeGen/IRBuilder.h`, forward-declared `llvm::RegionInfo`, `BasicBlock`, `Scop`, and `IslAstInfo`.

## Integration points
Sits between SCoP scheduling/AST generation and concrete IR emission. Other codegen helpers implement the detailed work under this interface.

## Risks
Global option variables must be initialized consistently. Vectorization choice and performance-monitoring flags alter generated IR shape.

## Test/build signals
Build signals come from consumers linking against the declarations. Runtime validation comes from Polly codegen and vectorization tests.
