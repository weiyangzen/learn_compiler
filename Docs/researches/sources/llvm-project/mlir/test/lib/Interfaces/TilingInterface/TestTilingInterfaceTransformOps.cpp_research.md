# Research: sources/llvm-project/mlir/test/lib/Interfaces/TilingInterface/TestTilingInterfaceTransformOps.cpp

## Purpose
This file implements Transform dialect test operations for exercising `TilingInterface`-based tiling, producer fusion, consumer fusion, partial-reduction tiling, custom loop generation, and fusability queries.

## Important APIs/Data Structures
- Generated op classes come from `TestTilingInterfaceTransformOps.h.inc` and `.cpp.inc`.
- Core APIs include `TilingInterface`, `TransformRewriter`, `TransformResults`, `TransformState`, `DiagnosedSilenceableFailure`, `scf::tileUsingSCF`, `scf::tileConsumerAndFuseProducersUsingSCF`, `scf::tileAndFuseConsumer`, and `scf::tileAndFuseConsumerOfSlices`.
- Helpers include `collectTiledAndFusedOps`, `applyTileAndFuseToAll`, `applyFuseConsumer`, `applyFuseConsumerUsingSlices`, `applyTileToAll`, and `applyTilingToAll`.
- The dialect extension is `TestTilingInterfaceDialectExtension`.

## Control Flow
Each transform op resolves payload handles from `TransformState`, validates that targets implement `TilingInterface` or loop-like interfaces, builds SCF tiling/fusion options from attributes, applies the transformation through SCF utilities, replaces original payload uses, erases dead originals when appropriate, and stores generated tiled operations and loops into transform results. Query ops only inspect producer or consumer slice fusability and emit remarks. The custom-loop op builds a linearized `scf.for`, delinearizes indices, emits insert-slice terminators, and returns custom loop handles.

## Dependencies
The file depends on Affine, Index, SCF, Tensor, Transform dialect, transform interfaces, static value utilities, structured op utilities, dominance, op implementation, TilingInterface, and LLVM debug support.

## Integration Points
`registerTestTilingInterfaceTransformDialectExtension()` adds the extension to a `DialectRegistry`, declaring dependent dialects and registering all generated transform ops. The implementation bridges transform IR handles to SCF tiling/fusion utilities used by structured-op tests.

## Risks
The code assumes handle cardinalities and loop ordering conventions used by tests. Replacement logic is delicate because fused producers may still have dominated external users. Custom loop generation handles only stride-one tensor tiling with nonzero tile sizes. Several failure paths report definite failures, so tests should check diagnostics carefully.

## Test/Build Signals
Signals include successful parsing of generated transform ops, expected tiled/fused payload IR, remarks from fusability queries, definite failures for unsupported targets or invalid tile settings, and no stale uses after replacement/erasure.
