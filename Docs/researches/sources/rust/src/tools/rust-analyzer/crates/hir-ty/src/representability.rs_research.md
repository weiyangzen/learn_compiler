# Research: sources/rust/src/tools/rust-analyzer/crates/hir-ty/src/representability.rs

## Purpose
This file detects infinitely-sized ADTs by recursively checking whether variants contain themselves through fields that contribute to representation.

## Important APIs/Data Structures
- `Representability` is either `Representable` or `Infinite`.
- `representability` is a salsa tracked query over `AdtId`.
- `representability_cycle` treats query cycles as infinite.
- Internal helpers include `variant_representability`, `representability_ty`, `representability_adt_ty`, `params_in_repr`, and `params_in_repr_ty`.

## Control Flow
The top-level query dispatches by ADT kind. Structs and unions check their single variant; enums check every variant. Field types are instantiated with identity args and recursively inspected. For generic ADTs, the code first checks the item itself, then recursively inspects only generic type arguments whose parameters appear in representation-relevant positions.

## Dependencies
It depends on HIR ADT/variant/generic metadata, database field type queries, and next-solver `Ty`, `TyKind`, `GenericArgs`, and `GenericArgKind`.

## Integration Points
`next_solver::util::sizedness_constraint_for_ty` uses representability to avoid treating infinitely recursive ADTs as requiring tail-sizedness constraints. The query also provides an incremental database result for other layout/type validity checks.

## Risks
The file has a FIXME about zero-length arrays; arrays always recurse into their element type. Only type arguments are inspected in `GenericArgKind`; const/lifetime arguments do not affect representability here. The param-index mapping assumes generic parameter ordering matches argument positions.

## Test/Build Signals
No direct tests are in this file. Recursive type and sizedness tests indirectly validate it. Salsa cycle handling is an explicit build-time safety signal for erroneous recursive definitions.
