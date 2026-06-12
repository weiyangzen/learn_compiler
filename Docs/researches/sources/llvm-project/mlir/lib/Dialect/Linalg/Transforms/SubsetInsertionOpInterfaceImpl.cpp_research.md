# Research: sources/llvm-project/mlir/lib/Dialect/Linalg/Transforms/SubsetInsertionOpInterfaceImpl.cpp

## Purpose

This file registers subset-related external interfaces for `linalg.copy`. It tells generic subset insertion infrastructure how a copy operation relates to destination subsets and how to extract the subset represented by the copy.

## Important APIs/data structures

- `registerSubsetOpInterfaceExternalModels` attaches the external models to `linalg::CopyOp`.
- `LinalgCopyOpSubsetOpInterface` implements `SubsetOpInterface`.
- `LinalgCopyOpInterface` implements `SubsetInsertionOpInterface`.
- The implementations use `equivalenceFn` callbacks to compare destination values.

## Control Flow

For `SubsetOpInterface`, `operatesOnEquivalentSubset` returns true only when another candidate is also a `linalg.copy` and both copies write equivalent output tensors. `operatesOnDisjointSubset` conservatively returns false because the file has no analysis proving disjointness.

For `SubsetInsertionOpInterface`, the source operand is the single input operand of `linalg.copy`. The equivalent subset check compares a candidate value with the copy's single output. Building a subset extraction returns that output value directly, and the required values list contains the same output.

## Dependencies

The file depends on the Linalg subset interface implementation header, Linalg IR, and MLIR subset operation interfaces.

## Integration Points

These external models let passes that reason about subset insertion or subset conflicts treat `linalg.copy` as an operation over the whole destination tensor. The registration is consumed through a `DialectRegistry` extension for the Linalg dialect.

## Risks

The implementation is deliberately conservative for disjointness and for non-copy candidates. That may miss optimization opportunities but avoids unsound alias/subset claims. It also assumes `linalg.copy` has single input and output operands, using `llvm::getSingleElement`.

## Test/build signals

Build signals include successful interface attachment to `linalg::CopyOp`. Test signals should cover equivalent copy destinations, non-copy candidates returning false, source operand discovery, subset extraction returning the output tensor, and registry-based interface availability.
