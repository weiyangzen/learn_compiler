# Research: sources/llvm-project/mlir/include/mlir/Dialect/OpenACC/OpenACCOps.td

## Purpose
`OpenACCOps.td` is the central TableGen specification for the MLIR OpenACC dialect operations, attributes, enums, resources, and operation base classes. It models source-level OpenACC constructs, normalized data-clause operations, recipes for private/firstprivate/reduction behavior, runtime/control operations, and finally includes the lower-level code-generation operations from `OpenACCCGOps.td`.

## Important APIs/Data Structures
- Core enum attrs include `ReductionOperator`, `VariableTypeCategory`, `LoopParMode`, `ParLevel`, `RecipeKind`, `DataClause`, `DataClauseModifier`, `DeviceType`, `GangArgType`, `CombinedConstructsType`, and `Construct`.
- Resource declarations model side effects on runtime counters, construct retention, and the current device id.
- `acc.bounds` and accessors (`get_lowerbound`, `get_upperbound`, `get_stride`, `get_extent`) normalize data-section bounds.
- `OpenACC_DataEntryOp` is the base for `private`, `firstprivate`, `reduction`, `deviceptr`, `present`, `copyin`, `create`, `nocreate`, `attach`, `getdeviceptr`, `update_device`, `use_device`, `declare_device_resident`, `declare_link`, and `cache`.
- `OpenACC_DataExitOp` bases model `copyout`, `delete`, `detach`, and `update_host`.
- Recipe ops `private.recipe`, `firstprivate.recipe`, and `reduction.recipe` are symbols with init/copy/combiner/destroy regions and `RecipeInterface`.
- Structured and runtime ops include `parallel`, `serial`, `kernels`, `data`, `enter_data`, `exit_data`, `host_data`, `loop`, `yield`, `terminator`, `declare_enter`, `declare_exit`, global constructor/destructor, `declare`, `routine`, `init`, `shutdown`, `set`, `update`, and `wait`.

## Control Flow
Compute constructs own regions and implement `ComputeRegionOpInterface`, `RegionBranchOpInterface`, and `OffloadRegionOpInterface`. Data clauses are represented as separate entry/exit operations whose results are threaded into structured constructs through `dataOperands`, private/reduction operand lists, and recipe symbols. `acc.loop` models loop bounds, collapse/tile and parallelism clauses, while terminators/yields close OpenACC regions and recipe bodies.

## Dependencies
This file includes MLIR control-flow, loop-like, side-effect, builtin type, enum, symbol, and common OpenACC/OpenACCMP interfaces. It also depends on `OpenACCAttributes.td`, `OpenACCBase.td`, `OpenACCOpsTypes.td`, `OpenACCOpsInterfaces.td`, `OpenACCTypeInterfaces.td`, and `AccCommon.td`. At the end it includes `OpenACCCGOps.td`, so code-generation ops share the same dialect namespace and generated op set.

## Integration Points
Frontends lower OpenACC syntax into these ops and attrs. Analysis and conversion passes consume helper methods declared in `extraClassDeclaration`, especially async/wait/device_type accessors, data operand accessors, and recipe-population helpers. Runtime lowering uses construct IDs and memory effects; GPU lowering consumes compute constructs or decomposed `acc.compute_region` operations from the included CG op definitions.

## Risks
The file has dense operand segment encoding for async/wait, `device_type`, `num_gangs`, data clauses, and loop metadata; verifier coverage is essential when mutating operands and their parallel attribute arrays. Data-clause decomposition preserves original clause intent through `dataClause` and `modifiers`, so losing those attrs can change OpenACC reference-counter or copy semantics. Reduction max/min variants have subtle floating-point parallelization rules; comments note additional verification still needed for some float-only operators.

## Test/Build Signals
The primary build signal is successful OpenACC dialect TableGen generation and compilation of generated op declarations/definitions. High-value tests include parser/printer round trips for every construct family, verifier failures for malformed operand segments or missing bounds, recipe region verification, canonicalization of data/compute constructs, and lowering tests for data clauses, loop conversion, host fallback, and GPU specialization.
