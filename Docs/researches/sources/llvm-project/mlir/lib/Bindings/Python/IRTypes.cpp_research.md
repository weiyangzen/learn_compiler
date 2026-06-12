# Research: sources/llvm-project/mlir/lib/Bindings/Python/IRTypes.cpp

## Purpose
This file populates the `mlir.ir` Python submodule with bindings for MLIR builtin and extensible types. It maps C API type constructors and query functions into nanobind classes such as integer, float, shaped, tensor, memref, tuple, function, opaque, and dynamic types.

## Important APIs/data structures
The important binding entry point is `populateIRTypes`, which calls `Py*Type::bind` for each exposed type wrapper. Type families expose static constructors like `IntegerType.get_*`, `IndexType.get`, float `get` methods, `VectorType.get`, `RankedTensorType.get`, `MemRefType.get`, `TupleType.get_tuple`, `FunctionType.get`, `OpaqueType.get`, and `DynamicType.get`. The file relies on wrapper classes declared elsewhere, including `PyType`, `PyIntegerType`, `PyShapedType`, `PyVectorType`, `PyRankedTensorType`, `PyMemRefType`, `PyDynamicType`, `PyAttribute`, `PyAffineMap`, `PyMlirContext`, and `DefaultingPyLocation`.

## Control Flow
Each `bindDerived` function attaches constructors and properties to an already-created Python class. Constructors generally convert Python containers to `std::vector<MlirType>`, `std::vector<int64_t>`, or `std::vector<MlirAttribute>`, call the MLIR C API, then wrap the resulting `MlirType` with the correct Python context. Checked constructors capture diagnostics via `PyMlirContext::ErrorCapture` and raise `MLIRError` when the C API returns null. `PyVectorType` has extra branching to accept either a boolean `scalable` sequence or explicit `scalable_dims`; `PyDynamicType` first resolves a `<dialect>.<type>` name through an extensible dialect before constructing or looking up the type ID.

## Dependencies
The file directly depends on `mlir-c/BuiltinTypes.h`, `mlir-c/BuiltinAttributes.h`, `mlir-c/ExtensibleDialect.h`, `mlir-c/Support.h`, and Python binding support from `IRCore.h`, `IRTypes.h`, and `NanobindUtils.h`. It uses the MLIR C API for all storage-unique type creation and inspection, and uses nanobind for Python overloads, enums, properties, and exceptions.

## Integration Points
`MainModule.cpp` invokes `populateIRTypes` while building the `_mlir.ir` submodule, so these bindings are part of the core Python extension. The exposed types are consumed by operation construction, attributes, rewrite/pass callbacks, and dialect-specific Python bindings. Dynamic type support integrates with extensible dialect registration through `PyDialects` and `mlirExtensibleDialectLookupTypeDefinition`.

## Risks
Most logic is thin wrapping over MLIR C APIs, so ABI/API drift in type constructors or wrapper declarations can break binding compilation. The `VectorType` scalable handling stores flags in `std::vector<char>` and casts to `const bool *`, which assumes compatible representation with what the C API reads. Several unchecked constructors still capture errors and throw on null, so callers may see exceptions even from methods named `get_unchecked`. Dynamic type lookup depends on dialects already being registered and loaded in the context.

## Test/build signals
Build coverage comes from compiling the `_mlir` Python extension and linking against the builtin type C API. Runtime signals should include Python tests that construct each type, query properties such as integer signedness, shaped rank/shape, memref layout/strides/memory space, vector scalability, tensor encoding, function inputs/results, opaque data, and dynamic type parameters. Negative tests should cover invalid complex element types, unranked shaped queries, invalid vector scalable dimension indices, invalid dynamic type names, and checked constructor diagnostics.
