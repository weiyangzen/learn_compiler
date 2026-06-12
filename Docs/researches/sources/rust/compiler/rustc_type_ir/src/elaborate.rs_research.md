# Research: sources/rust/compiler/rustc_type_ir/src/elaborate.rs

## Purpose

`elaborate.rs` expands predicates into predicates implied by them. It walks supertraits, const host-effect bounds, and type-outlives components so callers can reason over all assumptions implied by an initial predicate set.

## Important APIs and Data Structures

- `Elaborator<I, O>` is an iterator over original and implied obligations.
- `Elaboratable<I>` abstracts obligations that can expose a predicate and create child obligations.
- `ClauseWithSupertraitSpan` carries an elaborated clause with the span of the supertrait that produced it.
- `elaborate`, `supertrait_def_ids`, `supertraits`, and `elaborate_outlives_assumptions` are public entry points.
- `Filter` controls all implied predicates versus only self supertraits; `ElaborateSized` controls whether `Sized` is elaborated.

## Control Flow

`elaborate` seeds an `Elaborator` stack with deduplicated obligations using anonymized bound vars. Each iterator `next` pops one obligation, elaborates it, pushes unseen children, then yields the original obligation. Positive trait clauses expand through explicit implied predicates or explicit super predicates depending on mode. Host-effect clauses expand const implied bounds. Type-outlives clauses decompose the left-hand type into outlives components and create region or type outlives clauses when possible. Region-outlives, WF, projection, const-evaluatable, const-arg type, and unstable-feature clauses do not elaborate further.

`supertrait_def_ids` performs a DFS over explicit supertrait predicates and yields trait ids once. `supertraits` filters elaborated clauses down to trait refs. `elaborate_outlives_assumptions` expands generic-arg outlives assumptions after substitution.

## Dependencies

The module depends on `Interner` trait methods for explicit predicates, `SolverTraitLangItem::Sized`, outlives component extraction from `outlives`, `HashSet`, `smallvec`, binders, predicates, clauses, and `Unnormalized`.

## Integration Points

Elaboration is used by trait solving, well-formedness, object/vtable reasoning, supertrait lookup, implied bounds, and region/outlives reasoning.

## Risks

Deduplication anonymizes bound vars to prevent infinite recursion but can also affect how equivalent predicates are recognized. `Sized` elaboration is skipped by default for performance and handled elsewhere by solver logic; callers needing full hierarchy must opt in. Negative trait bounds intentionally imply no supertraits. Bound regions in outlives clauses are conservatively ignored.

## Test and Build Signals

Signals include supertrait transitive closure tests, implied outlives tests, const trait host-effect bounds, recursive supertrait definitions terminating, coherence paths using `elaborate_sized`, and no duplicate explosion in large predicate environments.
