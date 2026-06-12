# Research: sources/llvm-project/mlir/lib/Dialect/Bufferization/Transforms/Bufferize.cpp

## Purpose
Implements the one-shot bufferize pass wrapper plus generic `BufferizableOpInterface`-based bufferization driver helpers.

## Important APIs/data structures
Important APIs include `OneShotBufferizePass`, `parseHeuristicOption`, `BufferizationRewriter`, `bufferizeOp`, and `bufferizeBlockSignature`. It uses `OneShotBufferizationOptions`, `BufferizationState`, and `BufferizationStatistics`.

## Control Flow
The pass converts command-line/TableGen options into `OneShotBufferizationOptions`, validates incompatible options, configures memory-space and layout-map conversion callbacks, sets an op filter, and dispatches either module bufferization with function boundaries or operation bufferization without them. `bufferizeOp` optionally inserts copies before writes, gathers `to_buffer` ops, builds a postorder worklist of tensor-semantics ops, then bufferizes each allowed `BufferizableOpInterface` op while the custom rewriter records erased/inserted ops and statistics. It folds bridge pairs, erases dead `to_tensor`, and reports remaining unbufferized tensor-semantics ops unless unknown ops are allowed. `bufferizeBlockSignature` converts tensor block arguments to buffers and rewrites branch operands.

## Dependencies
Uses Bufferization IR/interfaces, one-shot analysis/module bufferization, tensor-copy insertion transforms, MemRef, diagnostics, control-flow and side-effect interfaces, pass manager, and generated pass definitions.

## Integration Points
This file is the generic driver used by the one-shot bufferization pass and by transform ops that call one-shot bufferization. Dialect-specific bufferizable op models plug into this driver.

## Risks
Option interactions are strict: `copy-before-write` conflicts with analysis-only, and conflict/alias-set printing requires analysis-only. Unsupported unstructured control flow is rejected unless an op implementation opts in. Unknown ops can either be tolerated or reported depending on options.

## Test/build signals
Tests should cover all option validation paths, complete versus partial bufferization, block signature conversion, dynamic memory-space settings, worklist updates after inserted ops, statistics, and rejection of unsupported CFG regions.
