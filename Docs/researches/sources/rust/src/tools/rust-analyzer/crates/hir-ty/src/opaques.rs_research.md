# Research: sources/rust/src/tools/rust-analyzer/crates/hir-ty/src/opaques.rs

## Purpose
This file handles opaque type ownership and hidden type discovery for return-position impl trait and type-alias impl trait. It isolates hidden-type queries to avoid unwanted inference-query dependencies.

## Important APIs/Data Structures
- `opaque_types_defined_by` collects opaque solver definition ids introduced by an inference body.
- `rpit_hidden_types` returns hidden types for function return-position impl traits.
- `tait_hidden_types` merges hidden types for type-alias impl traits from defining bodies.
- `tait_defining_bodies` locates trait/impl associated items that can define associated type position impl trait.

## Control Flow
Opaque collection scans function RPITs, TAITs on relevant associated type aliases, and associated items in trait/trait-impl containers. RPIT hidden types come directly from function inference. TAIT hidden types first count declared TAITs, build a non-body-analysis inference context, walk defining bodies, collect matching hidden types, unify multiple definitions through `ObligationCtxt::eq`, evaluate obligations, then fill missing entries with error types and resolve remaining inference variables.

## Dependencies
It depends on HIR definition/location APIs, `ImplTraits`, `InferenceResult`, `HirDatabase`, next-solver `DbInterner`, `Ty`, `TypingMode`, `ObligationCtxt`, and `ObligationCause`.

## Integration Points
Next-solver opaque ids, lowered predicates, inference results, and database queries all meet here. The firewall tracked queries are important for incremental dependency boundaries between inference computations.

## Risks
General TAIT support is explicitly not implemented outside associated contexts. Error recovery unifies hidden types to improve user experience, which may differ from rustc. Missing hidden types are converted to error types, so downstream callers must tolerate errors. The collection path has a FIXME for `#[define_opaque]`.

## Test/Build Signals
Opaque tests in `hir-ty/src/tests/opaque_types.rs` likely cover this indirectly. Build signals include salsa tracked queries and stored early-binder/stored type usage for stable query results.
