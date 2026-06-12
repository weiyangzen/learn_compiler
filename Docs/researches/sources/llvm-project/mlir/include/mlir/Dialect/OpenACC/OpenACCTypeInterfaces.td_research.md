# Research: sources/llvm-project/mlir/include/mlir/Dialect/OpenACC/OpenACCTypeInterfaces.td

## Purpose
`OpenACCTypeInterfaces.td` defines type interfaces that let source dialect types participate in OpenACC data mapping, privatization, copying, destruction, device-data checks, bounds generation, and reductions. This is the contract between OpenACC dialect operations and non-OpenACC type systems.

## Important APIs/Data Structures
- `PointerLikeTypeInterface` supplies pointee type/category queries and codegen hooks for allocation, free, copy, load, store, cast, and device-data classification.
- `MappableTypeInterface` is a richer variable-level contract with pointer recovery, size/offset computation, unknown-dimension detection, bounds generation, type category queries, private variable metadata, private init/copy/combiner/destroy generation, and device-data classification.
- `ReducibleTypeInterface` maps an OpenACC `ReductionOperator` to an optional `arith::AtomicRMWKind`.
- `VariableInfoAttr` appears in method signatures to carry language-specific metadata through recipe generation.

## Control Flow
OpenACC transformations call these interfaces when they need to materialize recipe bodies or reason about a variable independent of its source dialect. Defaults are conservative: many hooks return empty values, false, uncategorized types, or unknown sizes when the implementing type cannot provide safe behavior. `MappableType` can fall back to pointer-like values for `getVarPtr`.

## Dependencies
The file includes `mlir/IR/OpBase.td` and relies on generated OpenACC enums such as `VariableTypeCategory` and `ReductionOperator`. Method signatures reference MLIR `OpBuilder`, `Location`, `DataLayout`, `TypedValue`, LLVM `TypeSize`, and `arith::AtomicRMWKind`.

## Integration Points
Recipe population helpers in `OpenACCOps.td` depend on these hooks to create private, firstprivate, and reduction regions. Data-clause lowering uses size/offset/bounds and device-data hooks. Reduction lowering and atomic-combine generation use `ReducibleTypeInterface` to decide whether a reduction can become an atomic RMW.

## Risks
Incorrect interface implementations can silently change memory allocation, copy extent, or reduction semantics. The default size/offset behavior deliberately refuses bounded slices, so passes must handle `std::nullopt`. Implementers must keep `VariableInfoAttr` subclasses type-safe and must match allocation/destruction decisions across separate recipe regions.

## Test/Build Signals
Interface TableGen generation and compilation validate signatures. Tests should provide representative implementing types and verify private recipe generation, firstprivate copy generation, bounded array size handling, device-data classification, cast fallback paths, and reduction-to-atomic mapping for valid and invalid operator/type pairs.
