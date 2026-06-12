# Research: sources/llvm-project/mlir/include/mlir/Dialect/AMDGPU/IR/AMDGPUBase.td

## Purpose

`AMDGPUBase.td` defines the AMDGPU dialect record, its namespace, documentation, dependent dialects, and registration hooks.

## Important APIs and Data Structures

The key definition is `AMDGPU_Dialect : Dialect` with name `amdgpu`, C++ namespace `::mlir::amdgpu`, dependent dialects `ROCDL::ROCDLDialect`, `arith::ArithDialect`, and `gpu::GPUDialect`, default attribute/type parser-printers enabled, and extra declarations `registerAttributes()` and `registerTypes()`.

## Control Flow

TableGen uses this dialect definition as the parent for AMDGPU operations, attributes, and types. During dialect initialization, generated code and extra declarations support attribute and type registration.

## Dependencies

The file includes `mlir/IR/DialectBase.td`. Semantically it depends on ROCDL, arith, and GPU dialects because AMDGPU operations wrap AMD-specific intrinsics while interoperating with generic MLIR GPU and arithmetic abstractions.

## Integration Points

This base record is included by AMDGPU attributes, enums, types, and ops. It controls generated dialect declarations included by `AMDGPUDialect.h`.

## Risks

Dependent dialect changes affect parser/materialization availability. The dialect documentation sets design expectations: AMDGPU ops should wrap AMD-specific functionality only when MLIR-level abstraction adds value. Violating that boundary can duplicate ROCDL or generic dialect functionality.

## Test and Build Signals

Build signals include generated AMDGPU dialect declarations compiling and attributes/types registering. Test signals include loading the dialect, parsing AMDGPU IR, and verifying dependent dialect operations/types are available when needed.
