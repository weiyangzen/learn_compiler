# Research: sources/llvm-project/mlir/lib/Dialect/Affine/Analysis/Utils.cpp

## Purpose

`Utils.cpp` implements broad affine analysis utilities for memory dependence graphs, computation slice reasoning, memory region modeling, loop-nest introspection, bound checking, min/max simplification under constraints, and memory footprint estimation. The file supports affine loop fusion, slicing, dependence-preserving scheduling, and verification-style checks for affine memory accesses.

## Important APIs/data structures

- `LoopNestStateCollector` walks an operation tree and classifies affine reads, affine writes, non-affine memory reads/writes/frees, and affine `for` ops.
- `MemRefDependenceGraph::Node` helper methods count, query, and return load/store/free operations for a memref.
- `MemRefDependenceGraph` methods initialize and mutate a dependence graph over top-level block operations, with nodes carrying affine and non-affine memory accesses and edges carrying either memref dependences or SSA values.
- `ComputationSliceState` methods convert slice bounds to `FlatAffineValueConstraints`, clear and dump bounds, check slice validity, and check maximality.
- `MemRefRegion` computes a constrained region for affine read/write access, computes constant bounding boxes, unions regions, extracts lower/upper bounds, and estimates byte size.
- `MemRefAccess` wraps an affine read/write operation with `memref`, `indices`, `opInst`, rank, store detection, and equality by composed access map equivalence.
- Exported utilities include `getAffineForIVs`, `getEnclosingAffineOps`, `getAffineIVs`, `getNestingDepth`, `getNumCommonSurroundingLoops`, `computeSliceUnion`, `buildSliceTripCountMap`, `getSliceIterationCount`, `getComputationSliceState`, `insertBackwardComputationSlice`, `getMemoryFootprintBytes`, `getSequentialLoops`, `simplifyIntegerSet`, `simplifyConstrainedMinMaxOp`, and `findInnermostCommonBlockInScope`.

## Control Flow

Memory dependence graph initialization scans a block once. It creates graph nodes for affine loops, top-level affine reads/writes, live SSA producers, non-effect-free operations, and known control-flow region ops. `addNodeToMDG` walks each node operation with `LoopNestStateCollector`, records affine memory ops directly, and uses memory effect interfaces to conservatively record non-affine memory effects. After nodes are created, the graph adds SSA edges from producers to loop-nest users, then adds memref dependence edges between ordered node pairs that share a memref and have at least one store/free. With precise affine mode enabled, `mayDependence` performs affine dependence checks between affine load/store pairs and conservatively treats non-affine conflicts as dependent.

Graph mutation utilities keep `inEdges`, `outEdges`, and `memrefEdgeCount` synchronized. Fusion-oriented routines compute legal insertion points by checking paths and edge positions between source and destination nodes, then remap or remove edges after producer-consumer or sibling fusion.

Computation slice utilities convert loop and slice bounds into Presburger/flat affine constraints. Validity checks compare source domains with slice domains using set subtraction. Maximality checks first try a fast equality-style bound check, then fall back to Presburger set difference. `computeSliceUnion` computes dependences across operation pairs, derives temporary slices, aligns constraint variables, unions bounding boxes, materializes slice bounds, chooses insertion points, and validates the final slice.

`getComputationSliceState` projects dependence constraints to keep the requested loop depth, extracts slice IVs, lower/upper maps, operands, and insertion point, then clears slice bounds beginning at sequential loops or loops marked with `slice_fusion_barrier`, except for a specific parallel reduction/unit-slice case.

`insertBackwardComputationSlice` clones the source loop nest into the destination loop body, finds the corresponding cloned source operation by recorded nested positions, and rewrites cloned loop bounds from `ComputationSliceState`.

`MemRefRegion::compute` builds constraints from an affine access map, adds domains for loop/parallel IVs and constants, optionally applies slice bounds, composes the access map so memref dimensions become constraint dimensions, projects or localizes unwanted IVs, drops locals when requested, folds constants, and optionally adds static memref dimension bounds.

Bound checking computes a `MemRefRegion` for a load/store and intersects it with out-of-upper-bound and negative-index constraints per dimension. Min/max simplification augments a caller-supplied constraint system with dimensions for the min/max result and map results, computes a proven bound, proves every map result is bounded by that same value via contradiction, then returns an `AffineValueMap` replacement.

## Dependencies

The file depends on affine analysis, loop analysis, affine value maps, affine ops, memref IR, static value utilities, integer sets, Presburger relations, memory effect interfaces, region branch interfaces, LLVM set/vector utilities, and debug logging. It calls into dependence analysis (`checkMemrefAccessDependence`), loop parallelism analysis (`isLoopParallel`), affine constraint APIs (`FlatAffineValueConstraints`, `FlatLinearValueConstraints`, `PresburgerSet`), affine map alignment/canonicalization helpers, and memory effect queries.

## Integration Points

This is a central support file for affine loop fusion and affine transformation legality. `MemRefDependenceGraph` is structured around block-local top-level loop nests and operations, matching producer-consumer and sibling fusion workflows. Slice computation feeds transformation code that clones and retargets loop nests. `MemRefRegion` and bound checking integrate with affine memory verification and memory footprint heuristics. Loop introspection helpers are shared by dependence analysis, slicing, footprint estimation, and cyclic dependence checks in `LoopAnalysis.cpp`.

The `kSliceFusionBarrierAttrName` attribute is an integration hook for passes that want to prevent slicing past a loop. The `simplifyConstrainedMinMaxOp` API integrates affine min/max canonicalization with externally supplied invariants.

## Risks

- Many routines are intentionally conservative around unknown effects, unknown region semantics, dynamic shapes, non-identity memref layouts, locals in constraints, and failed dependence checks.
- `MemRefDependenceGraph::init` rejects unknown region-holding ops without `RegionBranchOpInterface`, which can block analysis on extensible dialect IR.
- `addNodeToMDG` can fail if memory effect values are not all memrefs after effect collection.
- `getFusedLoopNestInsertionPoint` assumes source and destination nodes are in the same block and relies on block order and dependence edges being current.
- Slice correctness depends on precise dependence constraints, successful variable alignment, and representable union bounding boxes. The file has TODOs about local variables, non-unit step slice trip counts, and more general slicing relations.
- `insertBackwardComputationSlice` has a TODO noting incorrect handling when the source loop IV list is zero-dimensional.
- `MemRefRegion` has limited support for dynamic dimensions and non-identity layouts in size estimation.
- Bound checking skips dynamic dimension sizes, so it may miss dynamic out-of-bounds cases.

## Test/build signals

The file is compiled in the Affine dialect analysis library. Strong test signals include affine loop fusion tests, dependence graph update tests, computation slice union tests, memref region and bound-check tests, affine min/max simplification tests, and memory footprint tests. Debug output uses `DEBUG_TYPE "analysis-utils"` and `LDBG`, which can expose graph initialization, region computation, slice validity, and dependence decisions in debug-enabled builds.
