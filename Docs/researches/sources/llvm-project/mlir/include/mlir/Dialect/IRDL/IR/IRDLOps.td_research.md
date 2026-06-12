# Research: sources/llvm-project/mlir/include/mlir/Dialect/IRDL/IR/IRDLOps.td

## Purpose

`IRDLOps.td` is the ODS definition file for the IRDL dialect operations. It describes how MLIR IR can declare dialects, operations, attributes, types, parameter constraints, operand/result/region schemas, and composable constraints that can later be loaded into dynamic MLIR definitions.

## Important APIs and Data Structures

- `IRDL_Op` is the local base class for all operations in `IRDL_Dialect`.
- `IRDL_DialectOp` models a symbol-table dialect declaration.
- `IRDL_TypeOp` and `IRDL_AttributeOp` define dynamic type and attribute symbols.
- `IRDL_OperationOp` defines dynamic operations and can contain `irdl.operands`, `irdl.results`, `irdl.attributes`, and `irdl.regions`.
- Constraint producers include `IRDL_IsOp`, `IRDL_BaseOp`, `IRDL_ParametricOp`, `IRDL_AnyOp`, `IRDL_AnyOfOp`, `IRDL_AllOfOp`, and `IRDL_CPredOp`.
- Schema operations include `IRDL_ParametersOp`, `IRDL_OperandsOp`, `IRDL_ResultsOp`, `IRDL_AttributesOp`, `IRDL_RegionOp`, and `IRDL_RegionsOp`.

## Control Flow

An IRDL module starts with `irdl.dialect`, which owns nested symbol definitions. Type and attribute definitions produce parameter constraints through constraint operations and finalize them with `irdl.parameters`. Operation definitions collect constraints for operands, results, attributes, and regions. Constraint values are SSA values of `!irdl.attribute` or `!irdl.region`, so later operations consume earlier constraint producers.

## Dependencies

The file includes IRDL dialect, attributes, types, and interfaces, plus side-effect, type-inference, symbol, and builtin attribute TableGen definitions. It depends on custom parser/printer hooks such as `SingleBlockRegion`, `NamedValueList`, `NamedValueListWithVariadicity`, and `AttributesOp` implemented outside this file.

## Integration Points

The generated op declarations feed IRDL parsing, verification, and runtime loading. Symbol references in `irdl.base` and `irdl.parametric` connect to IRDL symbol lookup. Verifier hooks connect to C++ implementations for structural rules, operand/result segment rules, and region constraints.

## Risks

The operation hierarchy is intentionally restrictive; loosening parent traits or region isolation can make invalid dynamic dialect definitions loadable. Variadic/optional operand and result declarations depend on segment-size attributes in generated operations. `irdl.c_pred` is not runtime-loadable because it embeds C++ predicates.

## Test and Build Signals

Build signals include successful ODS generation for IRDL ops and interfaces. Test signals should cover parser/printer round trips, duplicate child rejection via `AtMostOneChildOf`, symbol resolution for parametric constraints, verification of named/variadic lists, and dynamic dialect loading from valid and invalid IRDL modules.
