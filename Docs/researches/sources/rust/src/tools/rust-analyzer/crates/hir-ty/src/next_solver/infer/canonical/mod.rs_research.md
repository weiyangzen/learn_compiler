# Research: sources/rust/src/tools/rust-analyzer/crates/hir-ty/src/next_solver/infer/canonical/mod.rs

## Purpose
This module defines the public canonicalization contract for the inference context. It documents canonical queries, wires together canonicalization and instantiation submodules, and defines query-response data structures.

## Important APIs and Data Structures
- `InferCtxt::instantiate_canonical` creates fresh inference variables/placeholders for a canonical input and returns the instantiated value plus `CanonicalVarValues`.
- `InferCtxt::instantiate_canonical_var` maps one `CanonicalVarKind` to an inference variable or placeholder in the target universe.
- `QueryResponse` stores result variable values, region constraints, opaque type constraints, and the query's user value.
- `QueryRegionConstraints` stores outlives constraints and assumptions returned from a query.
- `QueryOutlivesConstraint` aliases `ArgOutlivesPredicate`.

## Control Flow
`instantiate_canonical` builds a local universe map, with root mapped to the current universe and higher canonical universes mapped to newly created universes. It then instantiates each canonical variable according to kind and applies those values to the canonical payload. `instantiate_canonical_var` creates type, int, float, region, and const inference variables for existential canonical variables, and creates mapped placeholders for universal canonical variables. For type variables with a `sub_root`, it records raw sub-unification against the earlier variable.

## Dependencies
The module depends on local canonical types, placeholders, `InferCtxt`, `UniverseIndex`, `CanonicalVarKind`, and rustc type IR traits. It also exposes the sibling `canonicalizer` and `instantiate` modules.

## Integration Points
Solver query setup uses `instantiate_canonical`; canonical response application uses `QueryResponse`. The sub-root handling connects canonical variable instantiation with inference sub-unification used by subtype relationships.

## Risks
Sub-root handling assumes the referenced previous value is a type inference variable; otherwise it panics. Universe creation is forward-looking and must remain aligned with canonicalizer universe remapping. Query responses include opaque and region data, so leaving fields empty in the wrong context can convert required constraints into ambiguity or unsound success.

## Test and Build Signals
Relevant signals include canonical input instantiation, higher-universe placeholder handling, subtype-related inference variables, query response round-tripping, and compilation failures when rustc canonical variable kinds change.
