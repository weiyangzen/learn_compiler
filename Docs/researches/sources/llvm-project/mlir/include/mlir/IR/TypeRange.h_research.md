# Research: sources/llvm-project/mlir/include/mlir/IR/TypeRange.h

## Purpose
Defines range abstractions for viewing MLIR types without materializing vectors, including direct type ranges and mapped ranges over values.

## Important APIs and Data Structures
`TypeRange` is an indexed accessor range backed by a `PointerUnion` over type arrays, value arrays, operands, results, and repeated values. `TypeRangeRange` adapts a range of ranges. `ValueTypeIterator` and `ValueTypeRange` map value-like ranges to their element types. `AttrTypeSubElementHandler<TypeRange>` enables sub-element walking/replacement, and `DenseMapInfo<TypeRange>` makes ranges hashable.

## Control Flow
Constructors record a base pointer and count for the backing representation. Dereference uses the owner kind to either return a stored `Type` or call `getType()` on a value/operand/result. Comparisons iterate elementwise.

## Dependencies
Depends on `Types.h`, `Value.h`, `ValueRange.h`, and LLVM pointer-union, repeated-value, and sequence utilities.

## Integration Points
Used by operation builders, verifiers, interfaces, folding code, and type utilities where APIs accept generic type sequences. It connects `ValueRange` and `OperandRange` to type-only algorithms.

## Risks
Most constructors borrow storage; arrays, initializer lists, and `Repeated` objects must outlive the range. `DenseMapInfo` uses sentinel pointer keys, so code must not confuse sentinel ranges with real ranges.

## Test and Build Signals
Tests should cover construction from arrays, values, operands, results, repeated types, equality, hashing, printing, and sub-element replacement. Compile signals come from clients using `TypeRange` in generic TableGen-generated APIs.
