# Research: sources/rust/compiler/rustc_type_ir/src/predicate_kind.rs

## Purpose

`predicate_kind.rs` defines the top-level enum categories for clauses and predicates used by the type system and trait solver. It separates predicates that can appear as where/implied clauses from broader obligations such as subtyping, coercion, dyn compatibility, normalization, and alias relation.

## Important APIs/Data Structures

- `ClauseKind<I>` includes trait, region outlives, type outlives, projection, const-arg-has-type, well-formedness, const evaluatable, host effect, and unstable feature clauses.
- `PredicateKind<I>` includes `Clause`, `DynCompatible`, `Subtype`, `Coerce`, `ConstEquate`, `Ambiguous`, `NormalizesTo`, and `AliasRelate`.
- `AliasRelationDirection` distinguishes equality from subtyping for alias relation predicates and implements display as `==` or `<:`.
- Manual `Debug` impls provide concise variant-specific formatting.

## Control Flow

The file is mostly data definitions. Control flow appears in formatting matches and in `AliasRelationDirection` display. Derived fold/visit implementations drive traversal through the predicate payloads, while selected fields such as unstable feature symbols are marked identity/ignored for folding and visiting.

## Dependencies

It depends on predicate structures from `predicate.rs`, `Interner`, derive macros, optional serialization/stable-hash macros, and standard formatting.

## Integration Points

`FlagComputation::add_predicate_atom` matches these enums to compute flags. `Predicate` and `Clause` traits in `inherent.rs` expose extraction and normalization policy around these variants. Solvers consume `AliasRelate`, `NormalizesTo`, `Ambiguous`, `HostEffect`, and clause predicates as their goal language.

## Risks

Adding a variant requires auditing flag computation, folding/visiting derivations, elaboration, upcasting, solver evaluation, diagnostics, and normalization policy. `ClauseKind` versus `PredicateKind` placement matters: only clauses represent where/implied bounds, while broader predicates may be solver-internal obligations.

## Test/Build Signals

Signals include exhaustive match failures, solver tests for each predicate category, diagnostics using debug formatting, unstable feature bound tests, const evaluatable/equate tests, and alias relation normalization tests.
