# Research: sources/llvm-project/mlir/include/mlir/Dialect/SPIRV/IR/SPIRVPrimitiveOps.td

## Purpose

This file defines SPIR-V primitive operations from section 3.52.19 of the SPIR-V specification. The operations are geometry-shader primitive emission markers.

## Important APIs/Data Structures

- `SPIRV_EmitVertexOp` models `OpEmitVertex`, has no operands or results, and emits current output variable values to the current primitive.
- `SPIRV_EndPrimitiveOp` models `OpEndPrimitive`, has no operands or results, and ends the current primitive without emitting a vertex.
- Both ops require SPIR-V 1.0 through 1.6, no extension, and capability `Geometry`.
- Both use the simple `attr-dict` assembly format and set `hasVerifier = 0`.

## Control Flow

These operations are side-effecting markers in shader control flow but are not MLIR terminators and have no regions. Their ordering in a geometry shader body determines primitive emission behavior.

## Dependencies

- Includes `mlir/Dialect/SPIRV/IR/SPIRVBase.td`.
- Uses `SPIRV_Op`, version/capability metadata, and generated assembly support from the SPIR-V base definitions.

## Integration Points

The ops are included by `SPIRVOps.td` and become available to geometry shader lowering and parsing. They integrate with SPIR-V capability validation through the `Geometry` capability and with surrounding function/control-flow ops from other SPIR-V files.

## Risks

- The SPIR-V spec restricts these instructions to cases with one stream, but no verifier is declared here.
- Because the ops have no operands, invalid placement can only be caught by contextual verification or downstream SPIR-V validation.
- Their side effects are implicit in shader output variables, so generic MLIR analyses must not treat them as ordinary pure no-op operations.

## Test/Build Signals

Parser/printer tests should cover `spirv.EmitVertex` and `spirv.EndPrimitive` with attributes. Capability tests should reject use without `Geometry`. Integration tests should verify placement in geometry execution model contexts.
