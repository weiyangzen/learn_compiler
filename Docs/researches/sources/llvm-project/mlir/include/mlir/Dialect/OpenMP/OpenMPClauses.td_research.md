# Research: sources/llvm-project/mlir/include/mlir/Dialect/OpenMP/OpenMPClauses.td

## Purpose

`OpenMPClauses.td` is the central declarative catalog of OpenMP dialect clause definitions. It defines reusable clause mixins that operations in `OpenMPOps.td` can compose for operands, attributes, traits, assembly formats, descriptions, and extra generated C++ declarations.

## Important APIs and Data Structures

- Each clause is modeled as an `OpenMP_<Name>ClauseSkip` class plus a preferred `OpenMP_<Name>Clause` definition with skip parameters disabled.
- Clause definitions cover affinity, alignment, allocation, cancellation, binding, collapse, copyprivate, critical names, depend/doacross, device, distribution schedule, exclusivity/inclusivity, filtering/finality/grainsize, device-address and device-pointer forms, heap allocation, host evaluation, `if`, branch modifiers, reductions, map, memory order, tasking, teams/thread controls, ordering, loop ranges, privatization, schedule, SIMD lengths, tile sizes, uniform values, and LLVM extensions such as `ompx_bare` and dynamic groupprivate.
- Many clauses define custom assembly hooks such as `custom<AffinityClause>`, `custom<AlignedClause>`, `custom<AllocateAndAllocator>`, `custom<DependVarList>`, `custom<MapClause>`, and similar parser/printer helpers.
- Several clauses attach extra helper methods, for example allocation count helpers or reduction accessor helpers.

## Control Flow

The file is TableGen input rather than executable code. Its control flow happens during TableGen expansion: operation definitions inherit clause arguments, assembly fragments, descriptions, traits, and extra declarations through `OpenMP_Op` composition in `OpenMPOpBase.td`. At parse/print time, generated assembly formats dispatch to the named custom parser/printer hooks for complex variable lists and clause-specific syntax.

## Dependencies

It includes `OpenMPOpBase.td`, side-effect interfaces, symbol interfaces, and built-in attributes. Clause argument types and enum attributes come from OpenMP base, enum, attribute, and type-interface definitions transitively included by `OpenMPOpBase.td`.

## Integration Points

OpenMP operation definitions compose these clauses to share one representation across multiple directives. Generated `OpenMPClauseOps.h.inc` and operation declarations feed `OpenMPClauseOperands.h`, operation builders, textual IR parsing/printing, verifier code, and dialect documentation.

## Risks

Clause definitions are high-blast-radius because a single clause mixin may affect many operations. Operand ordering, segment sizing, optional assembly fragments, and custom parser names must stay aligned with generated builders and implementation-side parser/printer functions. Attribute constraints such as positive alignment or minimum collapse count encode verifier policy and can reject previously accepted IR if changed.

## Test and Build Signals

Build signals include successful TableGen generation of clause operand helpers and OpenMP operation declarations. Test signals include parse/print round trips for every operation using these clauses, verifier tests for constrained attributes and matching variadic lengths, and OpenMP op TableGen verifier success during the build.
