# Research: sources/llvm-project/mlir/include/mlir/Dialect/LLVMIR/BasicPtxBuilderInterface.td

## Purpose

`BasicPtxBuilderInterface.td` defines the ODS op interface used by selected NVVM operations to describe how they lower to PTX inline assembly during NVVM-to-LLVM conversion.

## Important APIs and Data Structures

- `PtxPredicate` is an optional `i1` value used to guard PTX instructions.
- `BasicPtxBuilderOpInterface` is generated in namespace `::mlir::NVVM`.
- Interface methods include `getPredicate`, `getPtx`, `hasIntrinsic`, `hasSideEffect`, `makeConstantI32`, and `getAsmValues`.
- The default `getAsmValues` adds results as write operands, operation operands as read operands, and integer attributes as generated i32 constants.

## Control Flow

Operations implementing the interface provide a PTX instruction template through `getPtx()`. The conversion pass asks the op for predicate and operand/register mappings, optionally detects intrinsic-backed cases, then emits LLVM inline assembly. The default operand collection visits results, operands, and integer attributes in that order.

## Dependencies

The file includes enum attribute support, GPU compilation attribute interfaces, and LLVM op base definitions. It depends on `PTXRegisterMod` from the C++ header for generated method signatures.

## Integration Points

NVVM op TableGen definitions can use `DeclareOpInterfaceMethods<BasicPtxBuilderOpInterface>`. The generated interface declarations are included by `BasicPtxBuilderInterface.h` and consumed by NVVM conversion patterns.

## Risks

The order returned by `getAsmValues` is part of the contract with PTX placeholders. Ops with attributes that are not integer constants need custom implementations. Predicated PTX must omit predicate syntax from `getPtx()` because the interface layer injects it.

## Test and Build Signals

Build signals include generation of op-interface declaration and definition fragments. Test signals include default and custom `getAsmValues` implementations, predicate insertion, side-effect propagation, intrinsic fallback behavior, and generated inline assembly matching expected PTX constraints.
