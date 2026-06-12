# Research: sources/llvm-project/mlir/include/mlir/Dialect/SPIRV/IR/SPIRVMeshOps.td

## Purpose

This file defines SPIR-V dialect operations for the `SPV_EXT_mesh_shader` extension. The operations map reserved SPIR-V instructions used by task and mesh shader execution models into MLIR operation definitions.

## Important APIs/Data Structures

- `SPIRV_EXTEmitMeshTasksOp` models `OpEmitMeshTasksEXT`. It is an extended vendor op, has the `Terminator` trait, accepts three 32-bit unsigned or signless group counts and an optional payload pointer, and prints all operands with their types.
- `SPIRV_EXTSetMeshOutputsOp` models `OpSetMeshOutputsEXT`. It accepts 32-bit vertex and primitive counts, has no results, and uses the same simple operands-plus-types assembly format.
- Both ops declare availability requiring SPIR-V 1.4 through 1.6, extension `SPV_EXT_mesh_shader`, and capability `MeshShadingEXT`.

## Control Flow

`EmitMeshTasksEXT` is a block terminator and is specified to end further observable processing in a task shader block. It also semantically acts like a workgroup control barrier. `SetMeshOutputsEXT` is a regular operation used before mesh output writes. The file does not implement executable control flow; it encodes control-flow expectations through traits, descriptions, and operation placement constraints.

## Dependencies

- Includes `mlir/Dialect/SPIRV/IR/SPIRVBase.td`.
- Depends on SPIR-V base definitions for `SPIRV_ExtVendorOp`, integer constraints, pointer constraints, versions, extension symbols, and capabilities.

## Integration Points

The operations are included by `SPIRVOps.td` and become part of the generated SPIR-V dialect op set. They integrate with shader lowering and validation paths that need mesh/task execution model support. `EmitMeshTasksEXT` also integrates with MLIR block termination rules because of its `Terminator` trait.

## Risks

- The source comments state strict dynamic uniformity and execution model constraints, but `SetMeshOutputsEXT` explicitly has no verifier here and `EmitMeshTasksEXT` relies on checks outside this TableGen file.
- Optional payload must originate from a `TaskPayloadWorkgroupEXT` variable according to the spec; this is not represented by a narrow operand constraint.
- Incorrect placement of `EmitMeshTasksEXT` can invalidate block structure or SPIR-V semantics.

## Test/Build Signals

Parser/printer tests should cover forms with and without payload and the operand type list. Verifier or integration tests should check terminator placement, extension/capability availability, and execution-model restrictions. TableGen generation should fail if the extension/capability identifiers or operand constraints drift.
