# Research: sources/llvm-project/mlir/include/mlir/Dialect/SparseTensor/IR/Enums.h

## Purpose
Defines SparseTensor enum and lightweight utility types shared between MLIR IR code and the sparse runtime support library, deliberately avoiding dependencies on MLIR internals.

## Important APIs/data structures
- `index_type` defines the runtime ABI type used for MLIR `index`.
- `OverheadType` and x-macros enumerate coordinate/position overhead storage widths.
- `PrimaryType` and x-macros enumerate supported element value types, including real, integer, and complex types.
- `Action` encodes runtime sparse tensor construction actions.
- `LevelFormat`, `LevelPropNonDefault`, and `LevelType` encode sparse storage level formats and properties.
- Utility predicates classify primary types, level formats, and level-type validity.

## Control flow
This header is used both at compile time and by runtime dispatch code. X-macros drive generation of type-specialized code for all supported element/overhead combinations. `LevelType` construction validates legal format/property combinations.

## Dependencies
Only uses standard C++ headers such as `<cassert>`, `<cinttypes>`, `<complex>`, `<optional>`, and `<vector>` to avoid pulling MLIR into the runtime library.

## Integration points
SparseTensor encoding attributes, runtime calls, and lowering passes use these enums to agree on storage formats, overhead widths, value types, and construction actions.

## Risks
- Enum numeric values and bit encodings are ABI-sensitive for runtime calls.
- The file assumes `index_type` is 64-bit; targets with different index widths require a matching runtime.
- X-macro additions must update all consumers that instantiate type combinations.

## Test/build signals
Runtime and compiler builds should both include this header without MLIR dependencies. Tests should cover level-type construction/predicates, format string conversion, primary/overhead dispatch, and ABI-compatible runtime calls.
