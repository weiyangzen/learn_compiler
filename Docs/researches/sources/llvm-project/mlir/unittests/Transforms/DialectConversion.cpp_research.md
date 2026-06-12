# Research: sources/llvm-project/mlir/unittests/Transforms/DialectConversion.cpp

## Purpose
`DialectConversion.cpp` tests dynamic legality callback ordering and unknown-op legality behavior in MLIR dialect conversion.

## Important APIs and Data Structures
`ConversionTarget`, `addDynamicallyLegalOp`, `markUnknownOpDynamicallyLegal`, `isLegal`, `isIllegal`, `applyPartialConversion`, `applyFullConversion`, and unregistered `Operation` creation.

## Control Flow
A helper creates an unregistered `foo.bar` operation. Tests install dynamic legality callbacks returning either concrete booleans or `std::nullopt`, then query legal/illegal state and conversion results. Order tests record callback invocation sequence, while `ReturnNone` tests confirm partial conversion permits unknown legality but full conversion fails.

## Dependencies
Depends on MLIR dialect conversion transforms and GoogleTest.

## Integration Points
Dynamic legality is central to conversion targets for lowering pipelines where legality depends on operation attributes, types, or external state.

## Risks
Callback ordering changes can affect user conversion targets. Treating `std::nullopt` as true or false in the wrong context can make conversions unsound or overly strict.

## Test and Build Signals
Passing `DialectConversionTest.*` confirms dynamic legality callback semantics.
