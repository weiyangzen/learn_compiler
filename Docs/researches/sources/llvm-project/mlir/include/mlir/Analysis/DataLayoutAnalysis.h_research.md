# Research: sources/llvm-project/mlir/include/mlir/Analysis/DataLayoutAnalysis.h

## Purpose
`DataLayoutAnalysis.h` declares an analysis for querying active MLIR data layouts in nested IR. It caches `DataLayout` objects for operations that specify layouts and provides answers for layout above an operation or at-or-above an operation.

## Important APIs/Data Structures
`DataLayoutAnalysis` has a constructor `DataLayoutAnalysis(Operation *root)` that builds the layout cache from a root operation. `getAbove(Operation *)` returns the layout specified by the closest ancestor above the queried operation, or the default layout. `getAtOrAbove(Operation *)` includes the queried operation itself when it can specify a layout.

Internally, `layouts` maps operations to owned `DataLayout` instances. `defaultLayout` stores the fallback layout used when no ancestor specifies one.

## Control Flow
The constructor performs the setup for all cached layouts. Query methods walk or index the nested layout context to find the relevant layout boundary. `getAbove` excludes the operation being queried, while `getAtOrAbove` includes it, which matters for operations that introduce a new nested layout scope.

## Dependencies
The header forward-declares `Operation` and `DataLayout`, includes MLIR support utilities, and uses `llvm::DenseMap` plus `std::unique_ptr`. Actual layout semantics are provided by MLIR's data layout infrastructure outside this header.

## Integration Points
Passes that need target-specific size, alignment, or layout information can construct this analysis for a root operation and query nested operations. It integrates with operations that implement layout specification facilities and with `DataLayout` consumers in lowering and analysis code.

## Risks
The analysis is only valid for the IR state used at construction; layout-changing IR mutations require rebuilding it. The distinction between `getAbove` and `getAtOrAbove` is subtle and can cause off-by-one-scope layout bugs. The cache stores layouts by `Operation *`, so operation lifetime and mutation matter.

## Test/Build Signals
Tests should cover roots with no layout, nested operations with their own layout, queries on the specifying operation, and queries inside nested regions. Build issues will usually come from changes in `DataLayout` construction or the layout-specification interfaces used by the implementation.
