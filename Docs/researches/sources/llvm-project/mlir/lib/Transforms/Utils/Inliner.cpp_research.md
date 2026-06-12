# Research: sources/llvm-project/mlir/lib/Transforms/Utils/Inliner.cpp

## Purpose

This file implements MLIR's SCC-based inliner. It walks the call graph bottom-up, runs optional simplification pipelines on callable bodies, decides whether each resolved call should be inlined, performs inlining through `InliningUtils`, and removes callables that become provably dead.

## Important APIs/data structures

- `Inliner::doInlining` is the public implementation entry. It creates symbol/use tracking, builds the inliner interface, traverses SCCs, and erases dead callables at the end.
- `walkReferencedSymbolNodes` resolves symbol references in an operation to `CallGraphNode *` values using `SymbolTableCollection`.
- `CGUseList` tracks discardable call graph node uses, including top-level symbol references and nested references. It answers `isDead` and `hasOneUseAndDiscardable`, recomputes uses after optimization, drops call uses, and merges callee uses into callers after inlining.
- `CallGraphSCC` wraps the current SCC from `llvm::scc_iterator` and can remove nodes while updating the iterator with `ReplaceNode`.
- `collectCallOps` scans blocks for `CallOpInterface` operations, resolves their call graph targets, and records `Inliner::ResolvedCall` entries.
- `InlinerInterfaceImpl` specializes `InlinerInterface` to collect newly inlined calls in `processInlinedBlocks` and defer deletion of dead call graph nodes.
- `Inliner::Impl` owns the main SCC algorithm and reusable per-thread pass manager pipelines.

## Control Flow

`doInlining` constructs a `SymbolTableCollection`, `InlinerInterfaceImpl`, and `CGUseList`, then calls `runTransformOnCGSCCs`. The SCC walker copies each SCC before invoking the transformer so the transformer can mutate the SCC safely.

For each SCC, `inlineSCC` alternates between `optimizeSCC` and `inlineCallsInSCC` until no calls are inlined or the configured max iteration count is reached. `optimizeSCC` selects non-external, childless, isolated callable nodes and runs operation-specific or default optimization pipelines in parallel. After optimization, it recomputes symbol uses for those nodes.

`inlineCallsInSCC` collects direct call operations from live nodes in the SCC. It keeps an inline history chain so callsites introduced by inlining do not lead to infinite recursive inlining. For each call, `shouldInline` rejects terminator calls, self or two-node recursive cycles, ancestor-region inlining, unsupported multi-block callees, and unprofitable calls. Successful inlining may clone the callee region or inline it in place if the target has one discardable use. After inlining, use counts are updated, the original call is erased, and in-place targets are marked dead. Dead nodes are removed from the SCC and later erased by `InlinerInterfaceImpl::eraseDeadCallables`.

## Dependencies

The file depends on MLIR call graph support, `CallOpInterface`, `CallableOpInterface`, `SymbolOpInterface`, `SymbolTableCollection`, `InliningUtils`, threading utilities, side-effect interfaces for discardability of non-symbol ops, and pass manager infrastructure for callable optimization pipelines. LLVM SCC iteration and small containers provide traversal and bookkeeping.

## Integration Points

This implementation is the algorithmic backend for `mlir::Inliner`. It delegates dialect-specific legality and cost decisions to `InlinerInterface` and the owning `Inliner` configuration, especially `isProfitableToInline`, `getCloneCallback`, `getCanHandleMultipleBlocks`, `getOpPipelines`, and `getDefaultPipeline`. It integrates with the call graph for target resolution and with the symbol table for symbol reference tracking, including references that are not SSA uses.

Inlining itself is performed by `inlineCall`, which invokes `InlinerInterfaceImpl::processInlinedBlocks` before terminators are processed. That hook is how newly exposed callsites are appended to the current worklist.

## Risks

The highest correctness risk is stale symbol-use accounting because many call graph references are `SymbolRefAttr` values rather than SSA uses. `CGUseList` must be updated after optimization, after dropping a call, and after merging callee contents into a caller. Inlining in place is only safe when the callee has exactly one discardable use; otherwise the callee region must be cloned.

Recursive inlining avoidance is another sensitive area. The implementation blocks direct/self cycles, source-target cycles, ancestor-region inlining, and callsites whose inline history already contains the target. Multi-block callee handling is guarded by configuration and caller-region traits because some regions cannot accept unstructured control flow.

Parallel SCC optimization requires a stable pool of pass managers and pre-created nested analysis managers. Pass instrumentation or analysis state bugs would likely show up around `optimizeSCCAsync`.

## Test/build signals

Build coverage comes from compiling the MLIR transform/inliner libraries with call graph, symbol, and pass manager support. Runtime signals should include tests for bottom-up SCC traversal, recursive call rejection, in-place deletion of private discardable callables, symbol reference use tracking, nested callsites discovered during inlining, multi-block callee restrictions, and callable optimization pipelines. Threaded test configurations are useful for `optimizeSCCAsync` and per-thread pass manager reuse.
