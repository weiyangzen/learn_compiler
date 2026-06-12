# Research: sources/llvm-project/mlir/include/mlir/Dialect/IRDL/IR/IRDLAttributes.td

## Purpose
Defines IRDL-specific attributes and enums, primarily variadicity metadata for operand/result definitions.

## Important APIs/data structures
`Variadicity` is an I32 enum with `single`, `optional`, and `variadic` cases. `VariadicityAttr` wraps that enum as an IRDL dialect attribute with mnemonic `variadicity`. `VariadicityArrayAttr` represents arrays of variadicity attributes.

## Control flow
IRDL operation definitions use these attributes to mark operand/result definition cardinality. TableGen emits enum declarations/definitions and attr classes from this file.

## Dependencies
Includes `IRDL.td`, `AttrTypeBase.td`, and `EnumAttr.td`.

## Integration points
Generated `IRDLEnums.h.inc`, `IRDLEnums.cpp.inc`, `IRDLAttributes.h.inc`, and `IRDLAttributes.cpp.inc` are configured in the IRDL IR CMake file and included by `IRDL.h`.

## Risks
The default behavior for omitted variadicity is single; verifiers and printers must preserve that assumption. Enum case names are lower-case, so parser/printer expectations should match the documented syntax.

## Test/build signals
TableGen should generate enum and attr classes. IRDL parser/printer tests should cover single, optional, variadic, and array forms used by operand/result definitions.
