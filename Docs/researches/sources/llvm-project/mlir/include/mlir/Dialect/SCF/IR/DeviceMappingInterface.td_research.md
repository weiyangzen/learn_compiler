# Research: sources/llvm-project/mlir/include/mlir/Dialect/SCF/IR/DeviceMappingInterface.td

## Purpose
Defines generic attribute interfaces for mapping SCF parallel regions to virtual or physical device execution units.

## Important APIs/Data Structures
`DeviceMappingAttrInterface` requires `getMappingId`, `isLinearMapping`, and `getRelativeIndex`. `DeviceMaskingAttrInterface` requires builders for logical active IDs, activity predicates, and maximum physical ID count. `DeviceMappingArrayAttr` is a typed array accepting either mapping or masking interface attributes.

## Control Flow
The file is declarative. Runtime behavior is provided by attribute implementers that compute mapping IDs or generate IR predicates/IDs for masking.

## Dependencies
Depends on `mlir/IR/OpBase.td` and generated attribute interface infrastructure.

## Integration Points
`scf.forall` uses these interfaces for its `mapping` attribute, allowing target dialects such as GPU-like mappings to interpret dimensions without SCF knowing device-specific attributes.

## Risks
Mappings are intentionally generic; unsupported or ill-formed target mappings may be ignored by lowerings. Masking methods generate IR and must use the expected `i64` physical mapping ID shape.

## Test/Build Signals
TableGen generation of attribute interfaces is the build signal. Tests should cover attributes implementing the interface, `DeviceMappingArrayAttr` type checking, and `scf.forall` mapping round-trips.
