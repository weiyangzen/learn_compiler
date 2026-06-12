# Research: sources/llvm-project/mlir/include/mlir/Dialect/OpenMP/OpenMPEnums.td

## Purpose

`OpenMPEnums.td` defines enum and bit-enum attributes for OpenMP dialect clauses and lowering metadata. These enums give typed representations to OpenMP directive modifiers, map flags, scheduling modifiers, target execution modes, capture kinds, and related concepts.

## Important APIs and Data Structures

- Base classes `OpenMP_I32EnumAttr`, `OpenMP_BitEnumAttr`, and `OpenMP_EnumAttr` standardize enum generation for the OpenMP dialect.
- Enum attributes include declare-target capture/device type, depend/doacross kinds, requires flags, map flags, task depend kinds, data-sharing type, order and linear modifiers, reduction modifiers, schedule modifiers, target execution mode, variable capture kind, access-group modifier, and fallback modifier.
- `ClauseMapFlags` is a bit enum with storage/to/from/delete/private/implicit/present/attach/ref pointer/device pointer style flags.
- `ClauseRequires` is a bit enum for module-level OpenMP `requires` clauses.

## Control Flow

The file is TableGen input. Enum definitions generate C++ enum classes, attribute wrappers, string conversion helpers, and parser/printer support. At runtime, OpenMP operation attributes and module attributes use these generated enum attributes for strongly typed access.

## Dependencies

It includes `OpenMPDialect.td`, `mlir/IR/EnumAttr.td`, and generated `OpenMP/OmpCommon.td` directive declarations. Some enum choices mirror or complement LLVM frontend/OpenMP runtime concepts.

## Integration Points

`OpenMPAttrDefs.td`, `OpenMPClauses.td`, operation definitions, offload utilities, and C++ dialect code use these enum attributes. Generated enum headers are included through `OpenMPOpsEnums.h` and operation attribute headers.

## Risks

Numeric enum values and textual spellings are part of the IR contract. Reordering or renaming cases can break serialized MLIR, conversion code, and frontend mappings. Bit positions in map and requires flags must remain consistent with lowering code that interprets combinations.

## Test and Build Signals

Build signals include successful generation of `OpenMPOpsEnums.h.inc` and `.cpp.inc`. Test signals include parse/print round trips for enum attributes, verifier tests for operations using enum-valued clauses, and lowering tests that inspect map/requires/schedule/target execution flags.
