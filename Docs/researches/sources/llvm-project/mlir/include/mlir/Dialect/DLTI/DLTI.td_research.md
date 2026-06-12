# Research: sources/llvm-project/mlir/include/mlir/Dialect/DLTI/DLTI.td

## Purpose
Acts as the aggregation TableGen file for the DLTI dialect base definitions.

## Important APIs/Data Structures
The key exported definition is `DLTI_Dialect` from the included `DLTIBase.td`.

## Control Flow
Other DLTI TableGen files include this file to share the dialect definition without repeating base metadata.

## Dependencies
Depends on `mlir/Dialect/DLTI/DLTIBase.td`.

## Integration Points
Integrated by `DLTIAttrs.td` and CMake dialect generation rules.

## Risks
This file is intentionally small; changing include structure can break downstream TableGen files that expect `DLTI_Dialect` to be visible.

## Test/Build Signals
TableGen generation of DLTI attributes and dialect declarations is the build signal.
