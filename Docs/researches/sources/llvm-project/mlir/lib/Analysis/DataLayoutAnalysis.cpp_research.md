# Research: sources/llvm-project/mlir/lib/Analysis/DataLayoutAnalysis.cpp

## Purpose
Implements analysis for finding applicable `DataLayout` objects at or above operations.

## Important APIs/data structures
`DataLayoutAnalysis` stores a default layout and a map from operations to computed `DataLayout`s. `getAbove` returns the nearest ancestor layout. `getAtOrAbove` first checks the operation itself and then ancestors.

## Control Flow
Construction creates a default layout from an empty `DataLayoutOpInterface`, walks descendants of the root to compute layouts for operations implementing `DataLayoutOpInterface` and modules, then walks ancestors to compute enclosing layouts. Queries climb parent operations until a layout is found or return the default.

## Dependencies
Depends on data layout analysis headers, `ModuleOp`, MLIR operation APIs, data layout interfaces, support utilities, and C++ memory management.

## Integration Points
Analyses and transforms that need type size/alignment can query this analysis around the operation being transformed. It supports both explicit data-layout operations and modules.

## Risks
Layouts are computed once at analysis construction; IR mutations that change layout specs require invalidation/recomputation. If no ancestor layout exists, callers get the default layout, which may be less target-specific.

## Test/build signals
Tests should cover root layouts, descendant layouts, ancestor layouts, module-derived layouts, default fallback, and behavior after operations without data layout interfaces.
