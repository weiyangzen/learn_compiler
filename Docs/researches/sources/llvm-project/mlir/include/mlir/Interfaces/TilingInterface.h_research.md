# Research: sources/llvm-project/mlir/include/mlir/Interfaces/TilingInterface.h

## Purpose
This C++ header supplies the hand-written declarations used by the generated tiling interfaces. It defines result containers and reduction tiling strategy types that operation implementations and tiling transforms exchange.

## Important APIs/Data Structures
- `TilingResult` groups `tiledOps`, `tiledValues`, and `generatedSlices` produced by tiling or tile-and-fuse hooks.
- `ReductionTilingStrategy` describes full reduction tiling and two partial-reduction split strategies.
- `MergeResult` groups merge operations and replacement values after merging partial reductions.
- The header includes the generated `mlir/Interfaces/TilingInterface.h.inc`.

## Control Flow
There is no executable algorithm in this header. It establishes the value types that methods from `TilingInterface.td` return. Tiling passes call generated interface methods, receive `TilingResult` or `MergeResult`, and then splice or replace IR according to the returned operations and values.

## Dependencies
The header depends on structured op iterator types, builders, builtin types, operations, view-like interfaces, and MLIR support aliases. It must be included before the generated `.h.inc` so the generated method signatures can reference `TilingResult`, `MergeResult`, and `ReductionTilingStrategy`.

## Integration Points
SCF and transform dialect tiling utilities consume these containers when invoking `TilingInterface` and `PartialReductionOpInterface`. Operation interfaces implemented by dialect ops include this header to expose generated C++ interface declarations.

## Risks
The container fields are convention-based rather than strongly validated by the type system. A tiling implementation can return a `TilingResult` whose `tiledValues` count does not match the original op results, or whose `generatedSlices` are incomplete for fusion. Reduction strategy names must stay synchronized with the TableGen method contracts.

## Test/Build Signals
Compilation of generated tiling interfaces is the primary build signal. Runtime tests should exercise tiling transforms that inspect all three `TilingResult` vectors, partial reduction tiling with each `ReductionTilingStrategy`, and failure paths where hooks return `failure()`.
