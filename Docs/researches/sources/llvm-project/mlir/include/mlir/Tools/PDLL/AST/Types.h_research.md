# Research: sources/llvm-project/mlir/include/mlir/Tools/PDLL/AST/Types.h

## Purpose

`Types.h` defines the lightweight, uniqued type system used by the PDLL AST. It captures PDLL-level concepts such as attributes, operations, ranges, rewrites, tuples, MLIR types, and values.

## Important APIs and Data Structures

- `Type` wraps a `Storage *`, exposes `getTypeID`, `print`, `refineWith`, equality, hashing, and nullable semantics.
- `Type::Storage` stores the explicit MLIR `TypeID`.
- `detail::TypeStorageBase` implements StorageUniquer hooks for singleton and keyed storage.
- Concrete types include `AttributeType`, `ConstraintType`, `OperationType`, `RangeType`, `TypeRangeType`, `ValueRangeType`, `RewriteType`, `TupleType`, `TypeType`, and `ValueType`.
- `OperationType` stores optional operation name plus optional `ods::Operation *`.
- `TupleType` stores element types and optional element names.
- LLVM `DenseMapInfo` and `CastInfo` specializations make PDLL types usable with LLVM containers and `isa`/`cast`.

## Control Flow

Clients request instances with static `get(Context &)` methods. The AST context's storage uniquer interns singleton and keyed storage, so equality is pointer equality. Refinement merges compatible type information, such as adding a concrete operation name to a generic operation type.

## Dependencies

The header depends on MLIR support aliases, `StorageUniquer`, LLVM small-vector helpers, optional values, and forward-declared `pdll::ods::Operation`.

## Integration Points

`Nodes.h` uses these types on all expressions and variables. The parser assigns and refines them during semantic analysis. ODS operation metadata flows into `OperationType`, and code generation maps them back to MLIR C++/PDL concepts.

## Risks

Context lifetime governs all storage pointers. Keyed storage must copy string and array data into the allocator; otherwise temporary parser buffers would dangle. `RangeType` subclasses rely on `classof` checking element type. `refineWith` must reject incompatible merges or later codegen can emit invalid matcher/rewrite code.

## Test and Build Signals

Signals include AST type uniquing tests, PDLL semantic tests for operation-name refinement, tuple member lookup, range typing, LLVM casting from `Type`, and successful codegen for constraints and rewrites that use all core PDLL types.
