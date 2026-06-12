# Research: sources/llvm-project/mlir/include/mlir/Dialect/DLTI/DLTIBase.td

## Purpose
Defines the base DLTI dialect metadata and the native trait hook for default DLTI data layout behavior.

## Important APIs/Data Structures
`DLTI_Dialect` names the dialect `dlti`, uses C++ namespace `::mlir`, enables operation attribute verification, default attribute parser/printer, and declares string constants for DLTI top-level attributes and standard keys. `HasDefaultDLTIDataLayout` maps to a native op trait.

## Control Flow
TableGen emits the dialect class and trait declaration hooks. Implementations use the declared constants for attribute names and data-layout key lookup.

## Dependencies
Depends on MLIR `OpBase.td`.

## Integration Points
Included by `DLTI.td`, `DLTIAttrs.td`, and generated dialect declarations used by `DLTI.h` and `Traits.h`.

## Risks
The string constants are IR-level contracts; changing them breaks existing attributes and query users. The C++ namespace is unusual relative to many dialects and must match implementation code.

## Test/Build Signals
Build signals are generated DLTI dialect declarations. Tests should validate operation attribute verification and default data-layout trait behavior.
