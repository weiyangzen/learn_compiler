# Research: sources/llvm-project/mlir/lib/Dialect/Tensor/Transforms/RuntimeOpVerification.cpp

## Purpose
This file registers external `RuntimeVerifiableOpInterface` models for selected Tensor dialect operations. These models generate runtime assertions for casts, dimensions, element extraction/insertion, and extract-slice bounds.

## Important APIs/data structures
- `registerRuntimeVerifiableOpInterfaceExternalModels(DialectRegistry &)` is the public registration entry point.
- `CastOpInterface`, `DimOpInterface`, `ExtractInsertOpInterface`, and `ExtractSliceOpInterface` implement runtime verification generation.
- `generateInBoundsCheck` builds `lb <= value < ub` checks with arith comparisons and `arith.andi`.
- Uses `cf::AssertOp`, `scf::IfOp`, `tensor::RankOp`, `tensor::DimOp`, and constant index helpers.

## Control Flow
Registration attaches external models to `tensor.cast`, `tensor.dim`, `tensor.extract`, `tensor.extract_slice`, and `tensor.insert`, and loads Arith and ControlFlow dialects. Cast verification checks rank when casting from unranked to ranked and checks static result dimensions against runtime source dimensions when needed. Dim verification asserts the queried index is within runtime rank. Extract and insert verification combine per-dimension in-bounds checks. Extract-slice verification asserts offset validity, allows empty slices to start at the dimension boundary, and conditionally checks the last accessed position for non-empty slices.

## Dependencies
The implementation depends on Tensor runtime verification declarations, Arith, ControlFlow, SCF, Tensor IR, and `RuntimeVerifiableOpInterface`. Generated verification IR uses both control-flow assertions and SCF conditionals.

## Integration Points
The external models are consumed by runtime verification passes that query `RuntimeVerifiableOpInterface`. Registering the extension on `TensorDialect` makes verification available without modifying Tensor op definitions directly. The generated assertions use a caller-provided error-message callback so pass-level diagnostics can include operation context.

## Risks
The verification IR can add significant runtime overhead, especially for extract-slice because it emits checks per source dimension. The extract/insert template assumes ranked tensor operands and index counts matching rank. Some invalid static cases may already be rejected by normal verification; this file focuses on dynamic checks that cannot be decided statically.

## Test/build signals
Tests should verify generated `cf.assert` and `scf.if` IR for cast rank/shape, dim index bounds, extract/insert bounds, empty extract-slice boundary offsets, and non-empty slice end checks. Build coverage requires runtime verification interface users plus Arith, ControlFlow, SCF, and Tensor dialects.
