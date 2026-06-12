# Research: sources/llvm-project/mlir/lib/Interfaces/CastInterfaces.cpp

## Purpose
This file implements common cast operation folding and verification helpers, plus an external cast interface model for builtin `UnrealizedConversionCastOp`.

## Important APIs/data structures
`impl::foldCastInterfaceOp` folds identity casts by forwarding operands when operand and result type ranges match. `impl::verifyCastInterfaceOp` checks that a cast has results and that `CastOpInterface::areCastCompatible` accepts operand/result types. `UnrealizedConversionCastOpInterface` is an external model.

## Control Flow
Folding exits if there are no operands, then compares operand and result `TypeRange`s. Verification emits detailed diagnostics for empty results or incompatible type lists. Registration attaches the external model via a `DialectRegistry` extension for `BuiltinDialect`.

## Dependencies
It depends on cast interfaces, builtin dialect and ops, dialect registry extension APIs, and generated `CastInterfaces.cpp.inc`.

## Integration Points
Any cast-like op implementing `CastOpInterface` can reuse these helpers for common behavior. Builtin unrealized conversion casts become compatible with interface-based cast logic without making the IR build unit depend on Interfaces.

## Risks
Identity folding assumes one-to-one type equality and forwards values directly; non-identity semantic casts must rely on custom compatibility and folding. External model registration must be installed in contexts that expect builtin cast interface queries.

## Test/build signals
Signals include canonicalization tests for identity casts, verifier tests for incompatible casts, and build of `MLIRCastInterfaces`.
