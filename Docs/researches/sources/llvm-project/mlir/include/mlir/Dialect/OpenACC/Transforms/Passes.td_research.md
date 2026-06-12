# Research: sources/llvm-project/mlir/include/mlir/Dialect/OpenACC/Transforms/Passes.td

## Purpose

`Passes.td` is the TableGen pass registry contract for OpenACC MLIR transforms. It declares pass names, anchors, command-line options, summaries, long descriptions, and dependent dialects for OpenACC legalization, implicit data/routine/declare handling, host/device specialization, if-clause lowering, offload verification, compute lowering, recipe materialization, routine lowering, GPU routine movement, and bind rewriting.

## Important APIs and Data Structures

- `AccDeviceTypeOption` is a reusable pass option of type `mlir::acc::DeviceType` with command-line values `none`, `host`, `multicore`, `nvidia`, and `radeon`.
- Pass definitions include `LegalizeDataValuesInRegion`, `ACCImplicitData`, `ACCImplicitDeclare`, `ACCImplicitRoutine`, `ACCDeclareGPUModuleInsertion`, `ACCLegalizeSerial`, `ACCLoopTiling`, `ACCSpecializeForDevice`, `ACCSpecializeForHost`, `ACCIfClauseLowering`, `OffloadLiveInValueCanonicalization`, `ACCRecipeMaterialization`, `OffloadTargetVerifier`, `ACCComputeLowering`, `ACCRoutineLowering`, `ACCRoutineToGPUFunc`, and `ACCBindRoutine`.
- Key options include `hostToDevice`, `applyToAccDataConstruct`, `enableImplicitReductionCopy`, `defaultTileSize`, `enableHostFallback`, and `softCheck`.

## Control Flow

The file does not implement transformations directly. It feeds MLIR pass TableGen generation, which creates declarations/registration glue consumed by C++ pass implementations. Runtime control flow is implied by the declared pass contracts: implicit OpenACC passes analyze module or function IR, specialization passes rewrite constructs for host or device contexts, and lowering passes convert higher-level compute/routine constructs toward lower-level `acc.compute_region`, `scf`, and `gpu` forms.

## Dependencies

The file includes `mlir/Pass/PassBase.td`. Individual pass definitions declare dependent dialects such as `mlir::acc::OpenACCDialect`, `mlir::memref::MemRefDialect`, `mlir::arith::ArithDialect`, `mlir::gpu::GPUDialect`, `mlir::scf::SCFDialect`, and `mlir::func::FuncDialect`.

## Integration Points

Generated pass metadata is consumed by OpenACC transform headers and C++ registration. Command-line spellings such as `acc-implicit-data`, `acc-specialize-for-device`, and `acc-compute-lowering` become pipeline entry points. The shared `AccDeviceTypeOption` aligns multiple passes around the same target-device selection semantics.

## Risks

Changing pass names or option spellings breaks pipeline compatibility and tests that invoke `mlir-opt`. Dependent dialect lists must stay synchronized with implementation rewrites or pattern construction can fail when generated pass registration does not load required dialects. The descriptions encode semantic expectations for host fallback, implicit data, routine recursion, and offload verification, so stale text can mislead pass users and reviewers.

## Test and Build Signals

Build signals are successful TableGen generation of OpenACC pass declarations and successful compilation of pass registration code. Test signals include `mlir-opt` pipelines accepting every declared pass name, options parsing correctly, and dialect-dependent rewrites running without unknown-dialect failures in OpenACC transform tests.
