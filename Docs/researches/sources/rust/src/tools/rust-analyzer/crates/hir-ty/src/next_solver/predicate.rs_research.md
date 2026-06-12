# Research: sources/rust/src/tools/rust-analyzer/crates/hir-ty/src/next_solver/predicate.rs

## Purpose
This file adapts rustc type-ir predicates and clauses to rust-analyzer's `DbInterner`. It defines interned predicate storage, clause slices with cached type info, parameter environments, and conversion traits used throughout the next trait solver.

## Important APIs/Data Structures
- Type aliases expose rustc predicate forms such as `TraitRef`, `TraitPredicate`, `ClauseKind`, `PredicateKind`, `ProjectionPredicate`, and outlives predicates.
- `Predicate<'db>` interns a `Binder<PredicateKind>` with cached flags and outer binder data.
- `Clauses<'db>` interns slices of `Clause<'db>` with cached type information.
- `Clause<'db>` is a thin wrapper around a predicate known to be `PredicateKind::Clause`.
- `ParamEnv<'db>` stores caller-bound clauses.

## Control Flow
Predicate construction computes flags once, interns the result, and later exposes it through `IntoKind`. Fold/visit implementations delegate to rustc type-ir folder/visitor hooks. Upcast implementations convert many rustc forms into `Predicate` or `Clause`. Existential predicates are sorted and deduplicated before relating two dyn-trait predicate lists.

## Dependencies
The module depends on interning macros, `rustc_type_ir` flags/folding/upcast/elaboration APIs, `Binder`, `BoundVarKinds`, `GenericArg`, `Region`, `Ty`, and `TraitIdWrapper`.

## Integration Points
Solver goals, obligation fulfillment, trait elaboration, parameter environments, and object type handling all pass through these wrappers. `Clause::instantiate_supertrait` supports supertrait elaboration by shifting/combining bound variables and substituting the source trait reference.

## Risks
`stable_cmp_existential_predicate` is marked as not truly stable for projection/auto-trait ordering, which can affect deterministic object predicate comparison. The file contains many unsafe lifetime transmutes via interned storage. A duplicated `let inner = &self.interned.0;` is harmless but suggests careful review is needed around hand-written wrapper code.

## Test/Build Signals
Coverage is indirect through trait solving, dyn object coercion, supertrait, and coercion tests. The coercion tests include dyn unsizing and supertrait-cycle cases that depend on predicate and clause elaboration.
