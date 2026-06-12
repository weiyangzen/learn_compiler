# Research: sources/llvm-project/mlir/include/mlir/Dialect/XeGPU/IR/XeGPUTypes.td

## Purpose

`XeGPUTypes.td` defines the TableGen type system for XeGPU dialect operations. It establishes allowed scalar/vector constraints and the custom descriptor types that model GPU memory tiles, named barriers, and shared-local-memory descriptors.

## Important APIs and Data Structures

Key constraints include `XeGPU_IntType`, `XeGPU_FloatType`, `XeGPU_ScalarType`, pointer/base address types, DPAS operand/result vector shapes, offset/mask/value constraints, and gather/scatter base address types. Custom types are `TensorDescType`, `NbarrierType`, and `MemDescType`. `TensorDescType` carries shape, element type, optional block encoding, and optional distribution layout. `MemDescType` carries shape, element type, and optional memory layout.

## Control Flow

The file drives generated type classes. `TensorDescType` builders construct block descriptors with array length, boundary checks, memory space, and layout metadata. `MemDescType` helper declarations derive default strides, blocking attributes, column-major heuristics, block shapes, stride/shape layouts, and linear offsets. `NbarrierType` is a simple dialect type wrapper.

## Dependencies

It includes XeGPU attributes and dialect definitions plus builtin MLIR type support. Predicate classes depend on `XeGPUDialect::isSharedMemory`, `MemRefType`, `BlockTensorDescAttr`, `DistributeLayoutAttr`, and `MemLayoutAttr`.

## Integration Points

These types are the backbone of `XeGPUOps.td`: tensor descriptors feed block IO and atomics, memory descriptors feed SLM matrix loads/stores, and named barriers feed synchronization ops. Layout propagation and distribution passes inspect and rewrite descriptor layout attributes.

## Risks

Descriptor metadata must remain consistent with op verifiers and lowering assumptions. Defaults for memory space, boundary check, array length, strides, and blocking can silently affect code generation. `MemDescType` exposes helper declarations whose implementations must match the TableGen shape and layout contract.

## Test/Build Signals

Build signals include generated type classes and custom assembly format support compiling cleanly. Test signals include type parser/printer round trips, verifier coverage for descriptor rank/shape/encoding/layout, SLM memory-space predicates, and downstream op tests that prove descriptor helpers produce legal offsets and layouts.
