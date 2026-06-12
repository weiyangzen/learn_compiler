# Research: sources/llvm-project/mlir/include/mlir/Dialect/SMT/IR/SMTTypes.td

## Purpose
This TableGen file defines the SMT dialect's type system: booleans, infinite-precision integers, fixed-size bit-vectors, arrays, SMT function sorts, and uninterpreted sorts. It also defines reusable type constraints for SMT operations.

## Important APIs/Data Structures
`SMTTypeDef` is the shared base for dialect type definitions. `BoolType` and `IntType` have empty assembly formats with mnemonics `bool` and `int`. `BitVectorType` has a `width` parameter and verifier declaration requiring positive width. `ArrayType` has `domainType` and `rangeType`. `SMTFuncType` stores an array of domain types plus a range type, with inferred-context builders. `SortType` stores an identifier and optional sort parameters. Type constraints include `AnySMTType`, `AnyNonFuncSMTType`, and `AnyNonSMTType`.

## Control Flow
The file is declarative. TableGen emits type storage, builders, accessors, parsing/printing, and verifier declarations. Custom parsing is only used for function domain types through `custom<DomainTypes>`. Verification is generated as declarations for types with `genVerifyDecl`, with implementation expected elsewhere.

## Dependencies
The file includes `SMTDialect.td` and MLIR `AttrTypeBase.td`. It depends on MLIR parameter kinds such as `ArrayRefParameter`, `OptionalArrayRefParameter`, `StringAttr`, and type predicates implemented by helper functions declared in `SMTTypes.h`.

## Integration Points
These types are the constraints used throughout SMT op definitions. `SMTFuncType` is consumed by `DeclareFunOp` and `ApplyFuncOp`; `BoolType` is used by assertions, checks, comparisons, and quantifiers; `BitVectorType` and `IntType` anchor theory-specific files. Uninterpreted `SortType` connects to SMT-LIB sort declarations during export.

## Risks
Type verifier behavior is critical. A zero-width bit-vector, array with invalid SMT element types, nested function type, or malformed sort parameter list can produce invalid SMT-LIB or solver API calls. Function types are explicitly first-order, so transformations must not construct function-typed domains or ranges where SMT-LIB disallows them.

## Test/Build Signals
TableGen should emit type classes and verifier declarations without errors. Parser/printer tests should cover all assembly formats, including function domain formatting and optional sort parameters. Negative tests should reject zero-width bit-vectors and invalid nested function arrangements. Operation verifier tests should confirm that `AnySMTType` and `AnyNonFuncSMTType` constraints match the intended type boundary.
