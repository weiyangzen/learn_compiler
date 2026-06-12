# Research: sources/llvm-project/mlir/include/mlir/Dialect/IRDL/IR/IRDL.td

## Purpose
Declares the IRDL dialect in TableGen, including its documentation, namespace, and default parser/printer behavior.

## Important APIs/data structures
`IRDL_Dialect` has name `irdl`, C++ namespace `::mlir::irdl`, and default attribute/type parser-printer support. Its documentation describes SSA-based declarative dynamic dialect definitions using ops such as `irdl.dialect`, `irdl.operation`, `irdl.type`, and `irdl.attribute`.

## Control flow
TableGen consumes this dialect definition to generate dialect registration and hooks. Other IRDL TableGen files include it to attach attrs, types, and ops to the same dialect.

## Dependencies
Includes `mlir/IR/OpBase.td`.

## Integration points
Included by `IRDLAttributes.td` and likely by local IRDL op/type definitions. Generated dialect declarations are included from `IRDL.h`.

## Risks
The dialect documentation states IRDL is meant to be generated rather than handwritten; tooling should avoid optimizing for manual syntax at the expense of analyzability. Type constraints are represented as attributes, with MLIR types wrapped in `TypeAttr`, which clients must remember.

## Test/build signals
TableGen should emit the IRDL dialect include. IR parser/printer tests should confirm default attr/type parsing and dialect namespace behavior.
