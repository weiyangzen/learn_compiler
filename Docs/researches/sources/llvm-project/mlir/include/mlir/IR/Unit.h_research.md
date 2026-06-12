# Research: sources/llvm-project/mlir/include/mlir/IR/Unit.h

## Purpose
Defines `IRUnit`, a compact union wrapper for operation, region, block, and value IR objects, excluding types and attributes.

## Important APIs and Data Structures
`IRUnit` inherits `PointerUnion<Operation *, Region *, Block *, Value>`. It provides `print(raw_ostream &, OpPrintingFlags)` and an `operator<<`. LLVM `CastInfo` specializations allow `llvm::cast`-style access to stored alternatives.

## Control Flow
The wrapper carries one IR pointer-like object. Printing dispatches according to the active union member, using default flags that skip regions and use local scope.

## Dependencies
Depends on `OperationSupport.h`, LLVM `PointerUnion`, and raw streams, with forward declarations for core IR classes.

## Integration Points
Useful for diagnostics, analyses, and utilities that need to refer to an arbitrary structural IR object without templating over all possible IR node types.

## Risks
`Value` is stored by value in the pointer union, so null and pointer-like semantics must match `Value`'s traits. Consumers must still know which alternatives are valid for their algorithm.

## Test and Build Signals
Tests should cover construction and casting for each alternative, printing with default and custom flags, and use in containers or diagnostics that rely on pointer-union behavior.
