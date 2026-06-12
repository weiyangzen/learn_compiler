# Research: sources/llvm-project/mlir/lib/Dialect/SCF/Transforms/TileUsingInterface.cpp

## Purpose
This file implements SCF tiling and fusion algorithms for operations that implement `TilingInterface`. It can tile operations with `scf.for`, `scf.forall`, or custom loop headers, handle full and partial reductions, fuse producers into tiled consumers, fuse consumers of tiled loop results, and lower tilable operations to scalar `scf.for` loops.

## Important APIs/data structures
- `SCFTilingOptions` records tile-size, thread-count, loop-type, mapping, interchange, custom-loop, and reduction strategy settings.
- `tileUsingSCF(RewriterBase &, TilingInterface, const SCFTilingOptions &)` is the central tiling API.
- `tileReductionUsingScf` configures partial-reduction tiling for reduction dimensions.
- `tileConsumerAndFuseProducersUsingSCF` greedily tiles a consumer and fuses producer slices.
- `tileAndFuseProducerOfSlice` fuses one producer by replacing an `extract_slice` with the producer's tiled implementation.
- `yieldReplacementForFusedProducer` reconstructs yielded loop results for fused producers.
- `tileAndFuseConsumerOfSlices` and `tileAndFuseConsumer` fuse tilable consumers of insert-slice-like loop results.
- `lowerToLoopsUsingSCFForOp` lowers resultless tilable ops to scalar loop nests.
- Helper result structs include `SCFTilingResult`, `SCFTileAndFuseResult`, `SCFFuseProducerOfSliceResult`, and `SCFFuseConsumerOfSliceResult`.

## Control Flow
Tiling starts by verifying options, obtaining the operation iteration domain, materializing user tile sizes or deriving tile sizes from `num_threads`, checking iterator/reduction constraints, sanitizing tiled reduction dimensions, and applying optional interchange. It then creates initial destination tensors, generates the chosen loop nest, clones the original operation inside the loop body, asks `TilingInterface` or `PartialReductionOpInterface` for tiled implementations and result tile positions, and inserts tiled results into loop-carried destinations with `tensor.insert_slice` or `tensor.parallel_insert_slice`. Partial-reduction modes allocate expanded initial tensors and merge loop results after tiling.

Producer fusion tiles the consumer first, tracks generated `tensor.extract_slice` ops in a listener-backed worklist, finds untiled producers through loop iter args, asks a fusion control callback whether to fuse, replaces slices with tiled producer values, optionally yields reconstructed producer replacements from the loop nest, and applies cleanup patterns between worklist steps. Consumer fusion moves a tiled loop nest before its first user, clones insert-slice-like producers and the consumer, derives iteration-domain tiles from operand tiles, tiles the consumer in place, adds new loop init/yield values, and replaces old consumer results with new loop results.

## Dependencies
The file depends on SCF tiling interface declarations, slice analysis, topological sort utilities, affine and arith utilities, SCF utils, tensor IR, indexing utilities, dominance, pattern rewriting, destination-style and tiling interfaces, frozen rewrite pattern sets, greedy rewrite driver, LLVM scope-exit, type switch, and debug support.

## Integration Points
This is a major utility layer for transform dialect and dialect-specific tiling pipelines. It delegates operation-specific tiling logic to `TilingInterface`, destination handling to `DestinationStyleOpInterface`, and partial reduction logic to `PartialReductionOpInterface`. It emits standard tensor slice ops and SCF loops, which later bufferization, canonicalization, and lowering passes consume. Listener classes integrate cleanup patterns and replacement tracking with external rewriter listeners.

## Risks
The implementation has many structural assumptions: `num_threads` only works with `scf.forall`; partial-reduction strategies reject parallel-dimension tiling; `scf.for` consumer fusion expects perfectly nested loops; consumer fusion rejects consumers using loop results as DPS init operands; stride-one insert/extract slices are required in several reconstruction paths. Tiling with all zero tile sizes clones the op to avoid self-replacement hazards. Listener and replacement tracking must stay synchronized when loops are replaced during fusion. Dynamic tile sizes and thread-derived residual tile sizes can require affine min/max bounds to avoid negative or out-of-bounds tiles.

## Test/build signals
Tests should cover `scf.for`, `scf.forall`, and custom-loop tiling; all-zero tile sizes; interchange; num_threads-derived tile sizes; full and partial reduction strategies; DPS and non-DPS destination handling; producer fusion through extract slices and loop iter args; replacement-yield reconstruction; consumer fusion through insert slices and parallel insert slices; cleanup pattern application; and resultless lowering to scalar loops. Build signals include the tiling interface, tensor dialect, SCF utils, affine/arith utilities, and greedy rewrite infrastructure.
