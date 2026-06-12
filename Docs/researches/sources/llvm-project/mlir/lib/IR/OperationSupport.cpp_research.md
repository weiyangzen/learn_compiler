# Research: sources/llvm-project/mlir/lib/IR/OperationSupport.cpp

## Purpose
`OperationSupport.cpp` implements support types used by `Operation` and related IR APIs: named-attribute lists, operation construction state, operand storage and mutable operand ranges, result/value/type ranges, operation equivalence, and operation fingerprints.

## Important APIs/data structures
- `NamedAttrList` maintains a mutable attribute vector plus cached sorted `DictionaryAttr`, with duplicate detection, sorted insertion, lookup, set, and erase.
- `OperationState` accumulates location, name, operands, result types, attributes, successors, regions, and optional property initialization state before operation creation.
- `detail::OperandStorage` manages inline or dynamically allocated `OpOperand` arrays and supports resizing, erasing, replacing, and insertion-like replacement.
- `OperandRange`, `OperandRangeRange`, `MutableOperandRange`, and `MutableOperandRangeRange` provide immutable and mutable operand slices, including segmented operands tracked by `DenseI32ArrayAttr`.
- `ResultRange` and `ValueRange` provide range adaptors over operation results, operands, raw values, and repeated values.
- `OperationEquivalence` hashes and compares operations/regions with configurable flags for locations, discardable attributes, properties, and commutativity.
- `OperationFingerPrint` computes a SHA1-based fingerprint over mutable operation state.

## Control Flow
`NamedAttrList` keeps a sortedness bit and invalidates the cached dictionary whenever mutation changes attribute contents. `OperationState` owns temporary regions and property storage cleanup until operation creation consumes or copies them. `OperandStorage::setOperands` updates in place when sizes match, erases and recurses when shrinking, or resizes and rotates operands when growing. Resizing uses inline capacity first and then allocates power-of-two dynamic storage.

Mutable operand range updates call through to the owning operation and then adjust any segment-size attributes by the length delta. Equivalence comparison first checks operation metadata, properties, attributes, locations, operand equivalence, result types, then recurses into regions while maintaining block/value mappings. Commutative equivalence can sort unmatched equivalent values by opaque pointer. Fingerprinting walks an operation optionally with nested operations and hashes pointers, parent relationships, attributes, properties, blocks, block arguments, locations, operands, successors, and result types.

## Dependencies
The file depends on operation support headers, builtin attributes/types, op definition utilities, and LLVM SHA1. It uses MLIR values, operands, results, regions, block mappings, dictionary attributes, dense array attributes, and LLVM range algorithms.

## Integration Points
Builders and parsers populate `OperationState`; `Operation::create` consumes it. Dialect operation accessors use `MutableOperandRange` and segmented operand ranges. Canonicalization, CSE, testing utilities, and analysis code use `OperationEquivalence` and `OperationFingerPrint`. Attribute mutation and dictionary caching affect almost every operation construction path.

## Risks
Operand storage is manually managed and uses placement new, explicit destruction, rotations, and raw `malloc/free`; off-by-one or capacity errors would corrupt use-def lists. Mutable operand segment updates assume the segment attribute exists, is dense i32, and tracks the edited slice. `NamedAttrList` sortedness/cached dictionary invalidation must remain correct to avoid duplicate or stale attributes. Equivalence under commutativity relies on caller-provided value equivalence callbacks and sorted opaque pointers for the remaining unmatched operands.

## Test/build signals
Signals include tests for attribute list ordering/duplicate detection, segmented operand mutation, operand insertion/erasure with use lists intact, operation equivalence with nested regions and commutative ops, and fingerprint changes after mutations. ASan/UBSan builds are particularly valuable for operand storage and range adaptor changes.
