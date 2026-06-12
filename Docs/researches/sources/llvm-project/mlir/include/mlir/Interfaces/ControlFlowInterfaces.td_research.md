# Research: sources/llvm-project/mlir/include/mlir/Interfaces/ControlFlowInterfaces.td

## Purpose
Defines TableGen interfaces and traits for branch terminators, region-branching operations, select-like operations, and branch probability metadata.

## Important APIs and Data Structures
`BranchOpInterface` exposes successor operands, successor argument mapping, constant-driven successor selection, and type compatibility. `RegionBranchOpInterface` exposes entry successor operands/regions, successor regions, successor inputs, predecessors, predecessor values, invocation bounds, and extra graph/mapping helpers. `RegionBranchTerminatorOpInterface` exposes successor operands from terminators. `SelectLikeOpInterface`, `WeightedBranchOpInterface`, `WeightedRegionBranchOpInterface`, and `ReturnLike` complete the control-flow surface.

## Control Flow
Generated verifiers check branch successor operands, region-branch graph/type consistency, terminator invariants, and branch/region weights. Defaults dispatch from constant-aware methods to generic methods, derive predecessors by scanning all branch points, and derive predecessor values from successor operands.

## Dependencies
Includes `mlir/IR/OpBase.td`. Generated code depends on support declarations in `ControlFlowInterfaces.h`, region/block/value classes, dense i32 array attributes, and rewrite infrastructure.

## Integration Points
Implemented by CFG terminators, structured control-flow ops, loop-like ops, select-like ops, and transformations that need generic control-flow/value-forwarding semantics.

## Risks
Interfaces model side-effect-free value propagation along control-flow edges; dialects with more complex semantics need careful implementations. Weight attributes must match successor/region counts and have nonzero total. Missing region terminator interfaces can make analyses unsound.

## Test and Build Signals
TableGen generation, verifier tests for malformed branch/region edges, weight verification, select-like consumers, and region-branch canonicalization/inlining tests are key signals.
