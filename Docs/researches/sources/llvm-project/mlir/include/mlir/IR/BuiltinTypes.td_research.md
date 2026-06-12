# Research: sources/llvm-project/mlir/include/mlir/IR/BuiltinTypes.td

## Purpose
`BuiltinTypes.td` defines the builtin MLIR types required to model and validate core IR. It is a TableGen source for generated type declarations, definitions, constraints, documentation, parser/printer support, and verification hooks for the builtin dialect.

## Important APIs/Data Structures
- `Builtin_Type` is the local base class for builtin `TypeDef` records. It attaches each type to `Builtin_Dialect` and gives it a `builtin.<mnemonic>` type name.
- `ValueSemantics` is a native type trait used by tensors, vectors, and other value-like containers.
- Scalar and numeric records include `Builtin_Complex`, many `Builtin_Float*` records, `Builtin_BFloat16`, `Builtin_Float16`, `Builtin_Float32`, `Builtin_Float64`, `Builtin_Index`, and `Builtin_Integer`.
- Aggregate and container records include `Builtin_Function`, `Builtin_Graph`, `Builtin_MemRef`, `Builtin_RankedTensor`, `Builtin_Tuple`, `Builtin_UnrankedMemRef`, `Builtin_UnrankedTensor`, and `Builtin_Vector`.
- Several types declare generated or handwritten API fragments through `extraClassDeclaration`, such as integer signedness queries, function-like input/result manipulation, memref layout helpers, tensor clone helpers, tuple iteration, and vector scalable-dimension helpers.
- Interface traits are central: `DenseElementTypeInterface`, `FloatTypeInterface`, `QuantStorageTypeInterface`, `PtrLikeTypeInterface`, `ShapedTypeInterface`, and `VectorElementTypeInterface`.

## Control Flow
This file has declarative TableGen flow rather than C++ execution flow. Included base files define the dialect, type interfaces, quantization storage interface, and type constraints. Each `def` specializes `Builtin_Type`, supplies parameters/builders, optionally disables generated storage/builders, and marks verification declarations with `genVerifyDecl` when semantic checks are implemented elsewhere. Build-time TableGen emits C++ type declarations/definitions and constraint helpers from these records.

## Dependencies
- Includes `AttrTypeBase.td`, `BuiltinDialect.td`, `BuiltinTypeInterfaces.td`, `QuantStorageTypeInterface.td`, and `CommonTypeConstraints.td`.
- Depends on MLIR C++ concepts such as `MLIRContext`, `Type`, `Attribute`, `TypeRange`, `ArrayRef`, `SmallVector`, `AffineMap`, `MemRefLayoutAttrInterface`, `ShapedType`, and `BaseMemRefType`.
- Generated artifacts are wired by the neighboring `CMakeLists.txt` into `BuiltinTypes.h.inc`, `BuiltinTypes.cpp.inc`, and builtin type constraint include files.

## Integration Points
- The builtin dialect gets the IR's canonical scalar, shaped, function-like, opaque, tuple, memref, tensor, and vector types from this file.
- Operation definitions in other dialects refer to type constraints and generated C++ classes produced from these records.
- Assembly parsing/printing uses each type mnemonic and custom parser/printer generated or implemented for these types.
- Verifiers for complex element types, integer widths, memref layouts, tensor shapes, opaque dialect namespaces, and vector scalable dimensions are declared here and implemented in generated or C++ support files.
- Quantization and dense elements infrastructure depend on the interfaces declared on integer, float, index, and complex types.

## Risks
- Many records use `skipDefaultBuilders`, `genStorageClass = 0`, or custom storage classes, so generator assumptions must match handwritten C++ storage and builder implementations.
- Memory-space handling contains deprecated integer-based builder forms alongside attribute-based forms; changes risk breaking old callers or canonicalization behavior.
- Vector scalable dimension defaults must remain aligned with shape rank; otherwise `VectorType` instances can be malformed.
- Builtin type constraints are used pervasively across dialect ODS files, so renaming records or changing predicates can cause wide verification and build failures.
- Documentation examples are embedded in the TableGen descriptions; syntax drift here can make generated docs misleading.

## Test/Build Signals
- `mlir_tablegen(BuiltinTypes.h.inc -gen-typedef-decls)` and `mlir_tablegen(BuiltinTypes.cpp.inc -gen-typedef-defs)` are the primary build signals.
- `mlir_tablegen(BuiltinTypeConstraints.*.inc -gen-type-constraint-*)` exercises constraint generation from this file.
- Generated docs are built via `add_mlir_doc(BuiltinTypes BuiltinTypes Dialects/ -gen-typedef-doc)`.
- Parser/printer and verifier behavior is normally covered by MLIR textual IR tests that mention builtin type syntax such as `memref`, `tensor`, `vector`, integer signedness, and float mnemonics.
