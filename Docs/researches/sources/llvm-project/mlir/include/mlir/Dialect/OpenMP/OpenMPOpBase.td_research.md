# Research: sources/llvm-project/mlir/include/mlir/Dialect/OpenMP/OpenMPOpBase.td

## Purpose

`OpenMPOpBase.td` defines shared OpenMP dialect TableGen infrastructure: common types, type constraints, the canonical loop info type, reusable clause composition mechanics, and base classes for OpenMP operations and loop transformation operations.

## Important APIs and Data Structures

- `OpenMP_Type` is the base for OpenMP dialect type definitions.
- Type constraints and aliases include `IntLikeType` and `OpenMP_PointerLikeType`.
- OpenMP types include `OpenMP_MapBoundsType`, `OpenMP_AffinityEntryType`, `OpenMP_IteratedType`, and `CanonicalLoopInfoType`.
- `OpenMP_Clause` models reusable clause fragments with skippable traits, arguments, assembly format, description, and extra class declarations.
- `OpenMP_Op` composes operation traits, arguments, assembly format, descriptions, extra declarations, and optional single-region support from a list of clauses.
- `OpenMPTransform_Op` and `OpenMPTransformBase_Op` are bases for canonical-loop transformation operations using `LoopTransformationInterface`.

## Control Flow

The file uses TableGen meta-programming rather than runtime code. `OpenMP_Op` filters clause lists, concatenates inherited argument DAGs, builds required and optional assembly format fragments, joins descriptions, aggregates extra declarations, and conditionally creates a single region. Transform operation bases add canonical loop info operands and custom CLI assembly syntax.

## Dependencies

It includes OpenMP attribute definitions, dialect definition, operation interfaces, type interfaces, and MLIR `OpBase.td`. It depends on type-interface definitions for OpenMP-compatible pointer-like types and on loop transformation interfaces from OpenMP op interfaces.

## Integration Points

Nearly all OpenMP operation and clause definitions build on these classes. `OpenMPClauses.td` derives clause mixins from `OpenMP_Clause`, and `OpenMPOps.td` composes operations through `OpenMP_Op`. Canonical loop info operations and transform operations use these shared types and bases.

## Risks

This file has very high leverage: mistakes in clause aggregation, assembly generation, or trait de-duplication affect many operations. The generated assembly format uses `oilist` for optional clauses, so custom fragments must be compatible with MLIR format constraints. `CanonicalLoopInfoType` is non-runtime metadata; allowing it into ordinary value flows would break lowering assumptions.

## Test and Build Signals

Build signals include successful TableGen expansion of OpenMP operation definitions. Test signals include parse/print round trips for clause-composed operations, builder signatures with correct operand segment ordering, canonical loop transformation tests, and TableGen verifier success for OpenMP operations.
