# Research: sources/llvm-project/mlir/include/mlir/Dialect/OpenACC/OpenACCOpsInterfaces.td

## Purpose
`OpenACCOpsInterfaces.td` defines operation interfaces that decouple OpenACC analyses and transformations from concrete op classes. These interfaces identify compute regions, partial-entity accesses, global-symbol access patterns, rematerialization candidates, and offload regions.

## Important APIs/Data Structures
- `ComputeRegionOpInterface` provides `getAllocaBlock()`, defaulting to the first block of `getRegion()`.
- `PartialEntityAccessOpInterface` exposes `getBaseEntity()` and `isCompleteView()`.
- `AddressOfGlobalOpInterface` returns a `SymbolRefAttr` for address-of-global operations.
- `GlobalVariableOpInterface` exposes constant/device-data status and an optional init region.
- `IndirectGlobalAccessOpInterface` collects referenced symbol refs, optionally using an existing symbol table.
- `OutlineRematerializationOpInterface` marks memory-effect-free operations whose values should be recreated during outlining.
- `OffloadRegionOpInterface` exposes the region targeted by offloading and outlining.

## Control Flow
The interfaces do not implement transformations themselves, but they define how passes discover regions and symbol dependencies. `OutlineRematerializationOpInterface` adds verification that implementing operations are memory-effect free, making it safe for outlining code to clone or recreate them inside extracted regions.

## Dependencies
The file includes `mlir/IR/OpBase.td` and `mlir/Interfaces/SideEffectInterfaces.td`. Generated C++ lives under `::mlir::acc` and is consumed by concrete ops in `OpenACCOps.td` and `OpenACCCGOps.td`.

## Integration Points
Compute and offload passes can operate on interface types rather than hard-coded `parallel`, `serial`, `kernels`, or `compute_region` ops. Symbol validation and global dependency tracking use the global interfaces. Data-section and field/subarray analysis can use `PartialEntityAccessOpInterface` to recover the base entity for implicit data rules.

## Risks
Defaults assume a concrete op has `getRegion()` and a first block; applying these interfaces to incompatible ops will produce invalid generated code or runtime assertions. Rematerialization is only sound for memory-effect-free operations, so the verifier is a key safety net. Symbol collection depends on implementers honoring the optional symbol-table contract for performance and correctness.

## Test/Build Signals
Successful interface TableGen generation is the baseline. Tests should cover interface dispatch on concrete OpenACC ops, verifier rejection of rematerialization ops with side effects, and transformations that query global references or offload regions without depending on concrete operation names.
