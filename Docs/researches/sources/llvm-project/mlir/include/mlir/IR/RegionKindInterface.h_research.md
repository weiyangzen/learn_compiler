# Research: sources/llvm-project/mlir/include/mlir/IR/RegionKindInterface.h

## Purpose

`RegionKindInterface.h` exposes the generated C++ interface for operations to classify their regions as SSA CFG regions or graph regions. It also defines the C++ `RegionKind` enum, a native graph-region trait, and helper queries for SSA dominance assumptions.

## Important APIs/Data Structures

- `enum class RegionKind { SSACFG, Graph }` classifies operation regions.
- `OpTrait::HasOnlyGraphRegion` is a native trait for operations whose regions are all graph regions. It returns `RegionKind::Graph` and `hasSSADominance(false)`.
- `mayHaveSSADominance(Region &region)` returns whether a region may require SSA dominance.
- `mayBeGraphRegion(Region &region)` returns whether a region may be graph-like without SSA dominance.
- The generated interface declarations are included from `mlir/IR/RegionKindInterface.h.inc`.

## Control Flow

Registered operations that implement the generated `RegionKindInterface` provide static methods to classify regions by index. The helper queries inspect the owning operation and interface availability. If an op is unregistered or lacks the interface, `mayHaveSSADominance` is conservative and returns true. `mayBeGraphRegion` is permissive for unregistered operations but false for registered operations that do not implement the interface.

## Dependencies

The header includes `mlir/IR/OpDefinition.h` and the generated `RegionKindInterface.h.inc`. It depends on the TableGen definition in `RegionKindInterface.td` and on operation/region infrastructure.

## Integration Points

- Operations can implement `RegionKindInterface` to define region semantics.
- Operations with only graph regions can use `OpTrait::HasOnlyGraphRegion`.
- Dominance analysis and verification can query `mayHaveSSADominance`.
- Graph-region-aware transformations can query `mayBeGraphRegion`.

## Risks

- Missing interface implementations on registered operations default to SSA CFG assumptions, which may be wrong for graph-like regions.
- Unregistered operations are treated conservatively/permissively depending on the query, so analyses must handle uncertainty.
- Region indices passed to generated methods must match the owning operation's region layout.

## Test/Build Signals

This header is guarded by `MLIR_IR_REGIONKINDINTERFACE_H_`. Build coverage requires generating `RegionKindInterface.h.inc` and compiling operations that use the interface or trait. Tests should check registered ops with SSA CFG regions, graph regions, the `HasOnlyGraphRegion` trait, unregistered op behavior, and helper-query behavior for ops without the interface.
