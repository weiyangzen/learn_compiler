# Research: sources/llvm-project/mlir/lib/Dialect/Linalg/Transforms/EraseUnusedOperandsAndResults.cpp

## Purpose
This file canonicalizes `linalg.generic` operations by removing unused input operands, deduplicating repeated inputs and outputs, dropping dead tensor results when legal, and simplifying unused payload cycles. It reduces operand/result clutter while preserving loop-bound computability and payload semantics.

## Important APIs/data structures
The main exported function is `mlir::linalg::deduplicateOperandsAndRemoveDeadResults(RewriterBase &, linalg::GenericOp, bool removeOutputs)`. Pattern population functions are `populateEraseUnusedOperandsAndResultsPatterns` and `populateEraseUnnecessaryInputsPatterns`.

Important helpers include `isResultValueDead`, `deduplicateInputOperands`, `deduplicateOutputOperands`, and `populateOpPayload`. Dense maps track original-to-new input and output positions. `droppedOpOperands` is repeatedly checked with `genericOp.canOpOperandsBeDropped` to avoid losing shape-to-loop information.

Patterns include `DeduplicateAndRemoveDeadOperandsAndResults`, `RemoveUnusedCycleInGenericOp`, and `FoldDuplicateInputBbArgs`.

## Control Flow
Input deduplication skips operands not used in the payload when dropping them keeps loop-bound computation valid, and merges duplicates keyed by value plus indexing map. Output processing preserves all outputs for non-tensor semantics or when output removal is disabled. Otherwise, it drops dead results, merges redundant outputs keyed by output value, indexing map, and yielded value, and checks whether each drop keeps the operation shape-computable.

If anything changes, a new `GenericOp` is created with revised operands, maps, result types, iterator types, and copied unknown attributes. The old body is merged into the new op with block argument replacements, yield operands are trimmed for removed outputs, and live results are replaced. The cycle-removal and duplicate-input-block-argument patterns perform in-place simplifications that enable the main deduplication pattern.

## Dependencies
The file uses Linalg IR and transform declarations only. It depends heavily on Linalg destination-style APIs, region/block rewriting, `YieldOp`, affine indexing maps, and MLIR pattern infrastructure.

## Integration Points
These patterns are used by elementwise fusion cleanup and can be run as standalone canonicalization for `linalg.generic`. They are important after transforms that inline constants, fuse producers, or rewrite destinations because those transforms often leave duplicate or unused operands/results.

## Risks
The transform is specific to `GenericOp`, and output removal is limited to pure tensor semantics. Incorrect original-to-new position mapping would corrupt payload arguments or result replacements. Dropping operands is constrained by `canOpOperandsBeDropped`; tests should guard this because losing loop-bound information can create invalid Linalg ops. Unknown attributes are copied intentionally because they may be load-bearing.

## Test/build signals
Tests should check unused input removal, duplicate input merging, dead result deletion, redundant output merging, payload cycle removal, unknown attribute preservation, and the `removeOutputs=false` mode. Negative tests should cover operands needed for loop bounds, non-tensor semantics, live results, and block arguments with multiple uses.
