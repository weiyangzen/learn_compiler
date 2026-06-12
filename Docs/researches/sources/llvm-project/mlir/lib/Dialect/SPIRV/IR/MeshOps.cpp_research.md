# Research: sources/llvm-project/mlir/lib/Dialect/SPIRV/IR/MeshOps.cpp

## Purpose

`MeshOps.cpp` implements custom verification for SPIR-V mesh shader operations, currently focused on `spirv.EXT.EmitMeshTasks`.

## Important APIs/data structures

- `spirv::EXTEmitMeshTasksOp::verify()` validates the optional payload operand.
- Key data structures are `spirv::PointerType` and `spirv::StorageClass::TaskPayloadWorkgroupEXT`.

## Control Flow

The verifier checks whether a payload operand is present. If present, ODS guarantees it is a SPIR-V pointer, so the verifier casts to `PointerType` and requires its storage class to be `TaskPayloadWorkgroupEXT`.

## Dependencies

The file depends on SPIR-V enums, generated ops, and SPIR-V types. It uses MLIR value/type utilities through the generated operation class.

## Integration Points

This verifier attaches to the generated mesh operation declaration in `MLIRSPIRVDialect`. It complements ODS operand typing with the extension-specific storage-class rule.

## Risks

The verifier assumes ODS enforces the payload pointer type. If operand constraints change, the direct cast may need defensive handling. Additional mesh shader semantic rules may live in availability or target-environment validation rather than this small verifier.

## Test/build signals

Tests should cover `EXTEmitMeshTasksOp` with no payload, with a `TaskPayloadWorkgroupEXT` payload, and with a pointer payload in an invalid storage class. Build signal is successful compilation into the SPIR-V dialect library.
