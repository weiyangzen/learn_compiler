# Research: sources/llvm-project/mlir/lib/Dialect/Tosa/Transforms/TosaProfileCompliance.cpp

## Purpose
Implements profile and extension compliance checking for TOSA operations. It maps operation names and relevant operand/result type signatures to profile or extension requirements, then validates those requirements against a target environment and specification version.

## Important APIs/data structures
- `TosaProfileCompliance` owns generated `profileComplianceMap` and `extensionComplianceMap`.
- `ProfileInfoDepot` collects only profile-relevant operand, result, and attribute types for each op.
- `OpComplianceInfo`, `TypeInfo`, and `VersionedTypeInfo` describe expected signatures and required modes.
- `checkProfile`, `checkExtension`, and `checkInvalid` are the main query APIs.

## Control Flow
Construction defines `TypeInfo` values and includes generated compliance metadata. Population dispatch either custom-selects relevant operands, uses all operands/results, or skips type-invariant ops. Validation finds signature-matched entries, checks whether the target allows required profiles/extensions, checks spec-version compatibility, and emits detailed errors if no valid entry matches.

## Dependencies
Depends on `TosaProfileCompliance.h`, TOSA target environment concepts, generated `TosaComplianceData.h.inc`, LLVM string helpers, and TOSA op accessors.

## Integration Points
Consumed by `TosaValidation.cpp` when strict profile/spec alignment or invalid datatype-combination checks are enabled. Its generated metadata ties the compiler implementation to the external TOSA specification data.

## Risks
Incorrect `ProfileInfoDepot` operand selection can make valid ops fail or invalid ops pass. Generated metadata drift from op definitions or spec versions is high impact. `checkInvalid` builds a "did you mean" message from best type-signature match and assumes current type info is non-empty.

## Test/build signals
Tests should cover profile success/failure, extension success/failure, version mismatch, invalid datatype combinations, tensor-list ops with alternative arities, skipped shape/control-flow ops, and diagnostic content for near-miss signatures.
