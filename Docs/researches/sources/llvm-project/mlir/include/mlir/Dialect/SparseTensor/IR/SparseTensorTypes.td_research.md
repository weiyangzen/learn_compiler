# Research: sources/llvm-project/mlir/include/mlir/Dialect/SparseTensor/IR/SparseTensorTypes.td

## Purpose
This TableGen file defines custom sparse tensor dialect types beyond builtin tensor types. It covers storage metadata and first-class sparse iteration abstractions used by the sparse iterator and co-iterator IR.

## Important APIs and Data Structures
`SparseTensor_Type` is the base `TypeDef` class for sparse tensor dialect types.

`SparseTensor_StorageSpecifier` defines `!sparse_tensor.storage_specifier<#encoding>`, a metadata aggregate for storage layout state such as level sizes and position/coordinate/value memory sizes. It has builders from encoding, tensor type, and tensor value, and skips default builders so the encoding can be normalized for storage-relevant fields.

`SparseTensor_IterSpace` defines `!sparse_tensor.iter_space<#encoding, lvls = lo to hi>`, representing an extracted sparse iteration space over a contiguous level range. Extra declarations expose `getSpaceDim`, `getLvlTypes`, `isUnique`, and `getIteratorType`.

`SparseTensor_Iterator` defines `!sparse_tensor.iterator<#encoding, lvls = lo to hi>`, with methods to recover the corresponding iteration-space type, dimension, level types, and uniqueness.

Predicates and type constraints are provided as `SparseTensorStorageSpecifier`, `AnySparseIterSpace`, and `AnySparseIterator`.

## Control Flow
The file is declarative. TableGen emits type classes, parsers/printers using the custom `LevelRange` assembly, builders, and constraints. The generated C++ methods delegate iteration-space and iterator relationships through encoding plus level range parameters.

## Dependencies
It includes `SparseTensorAttrDefs.td` and `SparseTensorBase.td`, so it depends on sparse tensor encoding attributes, level types, and dialect definitions. Generated code is included by the SparseTensor dialect build.

## Integration Points
`StorageSpecifierType` is used by storage specifier ops and by sparse tensor codegen/storage-layout lowering. `IterSpaceType` and `IteratorType` are consumed by `sparse_tensor.extract_iteration_space`, `sparse_tensor.iterate`, `sparse_tensor.coiterate`, `sparse_tensor.extract_value`, and lowering passes that convert sparse iteration IR to SCF.

## Risks
The storage specifier is explicitly unstable and subject to change, so generated APIs should not be treated as a stable ABI. Iteration types require consistent encoding plus level ranges; verifier coverage is important because malformed ranges would later break sparse iteration lowering. The `isUnique` helpers infer uniqueness from the last level type, so changes in level-type semantics can affect coiteration legality.

## Test and Build Signals
The relevant build signal is successful generation of SparseTensor type declarations and definitions through the SparseTensor dialect. Tests should parse/print storage specifiers, iteration spaces, iterators, and operations using `lvls = lo to hi`, plus verifier tests for invalid level ranges and mismatched iterator/space uses.
