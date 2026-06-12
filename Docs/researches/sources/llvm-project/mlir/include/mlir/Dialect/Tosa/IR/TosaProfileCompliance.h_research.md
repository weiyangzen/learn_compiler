# Research: sources/llvm-project/mlir/include/mlir/Dialect/Tosa/IR/TosaProfileCompliance.h

## Purpose
Declares the TOSA profile and extension compliance checker used to validate whether an operation and its operand/result type combination are permitted by a selected `tosa::TargetEnv`.

## Important APIs/Data Structures
`TypeInfo` stores a type identity and bit width. `CheckCondition` distinguishes invalid, any-of, and all-of matching semantics. `VersionedTypeInfo` couples a vector of `TypeInfo` with a `SpecificationVersion`. `OpComplianceInfo<T>` stores required profiles or extensions, operand/result type sets, and matching condition. `OperationProfileComplianceMap` and `OperationExtensionComplianceMap` map operation names to compliance entries.

`ProfileInfoDepot` extracts the profile-relevant type information for an operation. It has generic `addType`, `addValue`, and `getInfo` APIs plus private population routines for ordinary operand/result sets, convolution-like ops, and data-layout ops. `TosaProfileCompliance` owns profile and extension maps and exposes `checkProfile`, `checkExtension`, `checkInvalid`, templated matching helpers, and debug stringification utilities.

## Control Flow
Construction of `ProfileInfoDepot` dispatches by operation and emits an op error if profile information cannot be populated. Compliance checking obtains operation-specific entries, computes the operation’s type information, finds entries whose type sets match, and compares required profiles/extensions against the target environment according to `anyOf` or `allOf` policy.

## Dependencies
The file depends on `TargetEnv.h` for selected specification/version/profile/extension information, `Passes.h` for TOSA transform declarations, MLIR `TypeID`, and common MLIR/TOSA entities such as `Operation`, `Value`, `Type`, `SmallVector`, and `LogicalResult`.

## Integration Points
The checker is intended for the TOSA validation pass declared in `Passes.td`. Its maps must align with operation names and availability metadata declared in TOSA TableGen files. It also depends on TOSA type bit-width utilities and target environment attributes attached by the `tosa-attach-target` pass.

## Risks
The header contains a misspelled include guard and method name spelling (`Compilance`, `populatationDispatch`), but those names are part of the current contract. Missing population dispatch for an op causes validation errors. Incorrect `TypeID`/bit-width comparisons can allow invalid datatype combinations or reject valid extensions, especially for BF16, FP8, MXFP, and INT64 combinations.

## Test/Build Signals
Compile signals come from template instantiation and implementation definitions matching these declarations. Behavioral signals are validation tests that attach target environments and verify accepted/rejected TOSA profile and extension combinations.
