# Research: sources/llvm-project/mlir/lib/Dialect/OpenACC/Transforms/OffloadLiveInValueCanonicalization.cpp

## Purpose
Canonicalizes live-in values for offload regions by sinking or rematerializing values that should not become outlined function arguments.

## Important APIs/data structures
The pass is `OffloadLiveInValueCanonicalization`. Helpers include `allUsersAreInsideRegion`, `getOriginalValue`, `isRematerializationCandidate`, and `canonicalizeLiveInValues`. It uses `OffloadRegionOpInterface`, `OutlineRematerializationOpInterface`, `AddressOfGlobalOpInterface`, `PartialEntityAccessOpInterface`, `ViewLikeOpInterface`, `OpenACCSupport`, constants, and topological sorting.

## Control Flow
For each offload region in a function, the pass repeatedly collects values defined above the region until convergence. Candidate values with all users inside the region have their defining op moved to the region start. Candidate values also used outside the region are topologically sorted, cloned into the region, and uses inside the region are replaced with cloned results.

## Dependencies
Depends on TopologicalSortUtils, Func, OpenACC analysis/dialect, symbol tables, side-effect/view interfaces, pass infrastructure, and region utilities.

## Integration Points
Runs before outlining/device lowering so constants, rematerializable metadata, and device-valid global address computations are local to offload regions. It tries to use a cached parent `OpenACCSupport` analysis before falling back to function-local analysis.

## Risks
Only defining ops of the live-in values are cloned; traced original values are used for candidacy but direct defining ops are rematerialized, which is intentional but subtle for view chains. Moving ops assumes all users are inside the region and that placement at region start is legal. It does not explicitly check side effects beyond candidate categories.

## Test/build signals
Tests should cover constants, rematerialization-interface ops, view/partial-entity chains, address-of valid declare globals, constant globals, sink versus clone paths, multi-iteration convergence, and noncandidate live-ins.
