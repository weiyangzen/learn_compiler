# Research: sources/llvm-project/mlir/include/mlir/Transforms/Inliner.h

## Purpose
Declares the public configuration and driver type for MLIR's SCC-based inliner. The file does not implement inlining; it exposes `InlinerConfig`, the `Inliner` orchestration class, and callback types used by the transform pass.

## Important APIs/Data Structures
`InlinerConfig` stores default and operation-specific optimization pipelines, a maximum SCC inlining iteration count, a clone callback, and whether multi-block callees can be handled. `Inliner::ResolvedCall` records a concrete call site together with source and target `CallGraphNode`s. `RunPipelineHelperTy` abstracts running nested pass pipelines, and `ProfitabilityCallbackTy` lets callers decide if a resolved call should be inlined.

## Control Flow
The main exposed entrypoint is `Inliner::doInlining()`. Construction wires together the root operation, `CallGraph`, owning `Pass`, `AnalysisManager`, pipeline runner, immutable config, and profitability predicate. The default clone callback either clones a source region into the destination region before `postInsertBlock` or splices the source blocks directly.

## Dependencies
Depends on `mlir/Analysis/CallGraph.h`, call interfaces, pass analysis/manager APIs, and `InliningUtils.h`. It also uses `llvm::StringMap` for operation-specific pipelines.

## Integration Points
The inliner pass can use this class to traverse SCCs in a call graph, optimize callable operations with nested pipelines, and inline with dialect-specific legality hooks from `InlinerInterface`. The clone callback is an extension point for custom block movement or conversion.

## Risks
`canHandleMultipleBlocks` is false by default; enabling it without a callback that restructures multi-block regions for single-block destinations can create invalid IR. The default clone callback splices blocks when not cloning, so callers must understand source-region ownership changes. Profitability is caller-supplied and may be too aggressive or too conservative.

## Test/Build Signals
The header is consumed by transform pass implementations and should compile with generated pass/interface headers available. Behavioral tests should exercise direct cloning, splicing, SCC iteration limits, per-op pipelines, and custom callbacks such as the referenced test in `mlir/test/lib/Transforms/TestInliningCallback.cpp`.
