# Research: sources/llvm-project/mlir/include/mlir-c/Dialect/SMT.h

## Purpose
This header declares C registration, type, and attribute APIs for the SMT dialect.

## Important APIs/Data Structures
It registers `SMT`/`smt` and exposes predicates/constructors for SMT array, bit-vector, bool, int, function, and sort types. It also exposes predicate-string validators and constructors for SMT bit-vector, bit-vector comparison predicate, and integer predicate attributes.

## Control Flow
C clients register/load the dialect, build SMT logical sorts and values, validate predicate strings before attribute construction, and classify SMT value/function types.

## Dependencies
Dependencies are `mlir-c/IR.h`.

## Integration Points
It integrates SMT dialect modeling with C clients that construct solver-oriented IR or inspect SMT types/attributes.

## Risks
Risks include invalid predicate strings, incompatible domain/range type arrays for functions, and sort identifiers/parameters that do not match downstream solver expectations.

## Test/Build Signals
Build signals are exported declarations and dialect-registration macro expansion. Tests should build each type family and validate accepted/rejected predicate strings.
