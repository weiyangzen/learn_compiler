# Research: sources/llvm-project/mlir/lib/Dialect/Bufferization/Transforms/OneShotAnalysis.cpp

## Purpose
This file implements One-Shot Bufferize analysis: it decides which tensor operands can bufferize in-place without read-after-write conflicts or writes to non-writable buffers. It also provides `runOneShotBufferize`, which runs analysis, inserts tensor copies where needed, and then bufferizes.

## Important APIs/data structures
The central type is `OneShotAnalysisState`, an `AnalysisState` extension with alias/equivalence union-find sets, an `inplaceBufferized` operand set, undefined tensor-use tracking, and caches for definitions and non-conflicting subset checks. Public APIs include `bufferization::analyzeOp` and `bufferization::runOneShotBufferize`.

Important helpers include `bufferizableInPlaceAnalysisImpl`, `hasReadAfterWriteInterference`, `wouldCreateReadAfterWriteInterference`, `wouldCreateWriteToNonWritableBuffer`, `areNonConflictingSubsets`, `equivalenceAnalysis`, and `bottomUpFromTerminatorsHeuristic`.

## Control Flow
Construction initializes alias/equivalence entries for all tensor-like values and marks operands that must bufferize in-place. `analyzeOp` checks preconditions, orders tensor-semantic ops according to the configured heuristic, analyzes every tensor operand, then performs equivalence analysis. For each operand, the analysis gathers aliasing reads/writes, checks dominance and repetitive-region constraints, honors subset-op exceptions and op-specific conflict hooks, and records in-place or out-of-place decisions.

After analysis, it gathers undefined tensor uses, lets bufferizable ops verify analysis invariants, and optionally annotates IR with in-place and alias-set attributes for tests.

## Dependencies
The implementation depends on BufferizableOpInterface, Bufferization ops, Bufferize/TensorCopyInsertion utilities, MemRef, dominance, control-flow interfaces, subset interfaces, iterator utilities, and LLVM debug/log/set utilities.

## Integration Points
`TensorCopyInsertion.cpp` consumes the analysis to insert explicit copies. `OneShotModuleBufferize.cpp` extends it across function boundaries. Op dialects participate by implementing `BufferizableOpInterface` methods for reads, writes, aliasing, subset behavior, writability, and verification.

## Risks
The analysis is intentionally conservative around unknown ops, unrestricted `to_tensor`, parallel/repetitive regions, unstructured control flow, and recursive function boundaries. Incorrect op interface implementations can force unsound in-place decisions, which the precondition and verify stages try to catch. The local source has duplicated comments in a few places; those are harmless but suggest generated or patched source should still be compiled.

## Test/build signals
Tests should cover analysis heuristics, conflict annotation, alias-set dumps, non-writable tensors, subset insertion/extraction exceptions, loops/repetitive regions, parallel-region privatization, unknown ops, unrestricted `to_tensor` rejection, and `copyBeforeWrite`/`testAnalysisOnly` option combinations.
