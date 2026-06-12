# Research: sources/rust/src/tools/rust-analyzer/crates/hir-ty/src/next_solver/opaques.rs

## Purpose
This next-solver module defines interned data wrappers for opaque-type keys, predefined opaque mappings, solver definition-id slices, and external constraints produced by solving opaque/type goals.

## Important APIs/Data Structures
- `OpaqueTypeKey<'db>` aliases rustc type-ir opaque keys over `DbInterner`.
- `PredefinedOpaques` interns `(OpaqueTypeKey, Ty)` pairs.
- `ExternalConstraints<'db>` wraps `ExternalConstraintsData<'db>` in a GC-interned object.
- `SolverDefIds` interns slices of solver definition identifiers.

## Control Flow
Construction methods transmute `'db` data to `'static` for storage inside interned GC values, then transmute references back when accessed. `TypeVisitable` and `TypeFoldable` implementations manually visit/fold region constraints, opaque types, and normalization nested goals and re-intern folded data.

## Dependencies
It depends on local interning macros, `rustc_type_ir::solve::ExternalConstraintsData`, `rustc_ast_ir::try_visit`, `SliceLike`, and next-solver `Ty`, `DbInterner`, and `SolverDefId`.

## Integration Points
The interned structures are part of the solver's data model for opaque types and external obligations. They are consumed by fulfillment/canonicalization paths that need stable, cheap-to-copy handles for opaque constraints.

## Risks
The file relies on unsafe lifetime transmutes, so correctness depends on all values being interned in a database lifetime that outlives uses. Folding reconstructs constraints by cloning collections; missed fields would silently drop solver information. The module is mostly storage, so semantic bugs may appear far from this file.

## Test/Build Signals
There are no local tests. Opaque type tests and any next-solver goal that returns external constraints indirectly validate that these interned wrappers preserve fold/visit behavior.
