# Research: sources/llvm-project/mlir/include/mlir/Dialect/SPIRV/IR/SPIRVOps.h

## Purpose

This public C++ header is the central declaration header for SPIR-V dialect operations. It includes required MLIR interfaces, SPIR-V dialect support headers, generated availability declarations, and generated op class declarations.

## Important APIs/Data Structures

- Includes core SPIR-V headers for attributes, types, operation traits, and TOSA operation helpers.
- Includes MLIR interfaces used by generated ops: bytecode, call, control flow, function, infer type, side effect, alignment, and operation implementation support.
- Defines `GET_OP_CLASSES` before including `mlir/Dialect/SPIRV/IR/SPIRVOps.h.inc`, which materializes generated C++ classes for all operations declared by TableGen.
- Specializes `llvm::PointerLikeTypeTraits<mlir::spirv::FuncOp>` so `spirv::FuncOp` can be stored in LLVM pointer-like containers with three available low bits.

## Control Flow

The header does not implement algorithmic control flow. It establishes include and declaration order so generated operation classes can compile and be used by downstream C++ code.

## Dependencies

- Depends on generated `SPIRVAvailability.h.inc` and `SPIRVOps.h.inc`.
- Depends on SPIR-V attributes, types, traits, TOSA ops, and image interfaces.
- Depends on numerous MLIR interfaces that individual generated operations advertise.
- Depends on LLVM `PointerLikeTypeTraits` support for pointer-like storage integration.

## Integration Points

This is the primary include for C++ users that need SPIR-V operation classes. It connects TableGen declarations from `SPIRVOps.td` and included operation files to C++ APIs. The `FuncOp` pointer-like specialization integrates SPIR-V functions with LLVM ADTs such as dense maps or pointer unions.

## Risks

- Include order is important: generated op declarations need traits, types, attributes, and interfaces available first.
- Adding operations with new interfaces requires this header to include the corresponding interface declaration.
- The low-bit count for `FuncOp` must remain consistent with MLIR operation pointer alignment assumptions.

## Test/Build Signals

Compile failures in SPIR-V dialect users are the primary signal for missing includes or generated declaration drift. Unit or integration tests that use `spirv::FuncOp` in LLVM pointer-like containers can cover the `PointerLikeTypeTraits` specialization indirectly.
