# Research: sources/rust/src/tools/rust-analyzer/crates/hir-ty/src/next_solver/infer/traits.rs

## Purpose

This file defines obligation data structures and small helper APIs for trait resolution in the next-solver inference context. It packages predicates with cause, environment, and recursion depth, and exposes conservative checks for whether a type is known to meet a trait bound modulo regions.

## Important APIs and Data Structures

- `ObligationCause` stores the span explaining why an obligation exists.
- `Obligation<'db, T>` stores `cause`, `param_env`, `predicate`, and `recursion_depth`.
- Type aliases `PredicateObligation`, `TraitObligation`, and `PredicateObligations` specialize common obligation forms.
- `ObligationInspector<'db>` is a callback signature for observing root obligation evaluation.
- `Elaboratable` for `PredicateObligation` creates child obligations from elaborated clauses.
- `type_known_to_meet_bound_modulo_regions` builds and evaluates a trait-ref obligation.

## Control Flow

Obligations are created with `Obligation::new` or `with_depth`, converting predicates through `Upcast`. Nested obligations can inherit depth via `set_depth_from_parent`. Equality and hashing intentionally ignore cause and recursion depth, comparing only parameter environment and predicate for performance. `PredicateObligation::flip_polarity` flips the predicate while preserving metadata. Bound checks create a trait reference, evaluate it, and require `must_apply_modulo_regions`.

## Dependencies

The file depends on `rustc_type_ir` elaboration and solver certainty types, `hir_def::TraitId`, tracing, local next-solver `Goal`, `ParamEnv`, `Predicate`, `TraitRef`, `Ty`, and `InferCtxt`.

## Integration Points

Fulfillment, selection, lattice operations, proof-tree inspection, and relation code all use `Obligation` as the common carrier for generated goals. `Elaboratable` allows supertrait and where-clause elaboration to preserve the current obligation environment. `as_goal` and `From<Obligation>` bridge obligations into solver goals.

## Risks

Ignoring cause and recursion depth in equality/hash is intentional but means obligation sets cannot distinguish diagnostics or stack depth. `type_known_to_meet_bound_modulo_regions` is documented as questionable and conservative toward "not known"; relying on it for positive reasoning can produce incomplete behavior. Child obligations reset recursion depth to zero until later evaluation code updates it.

## Test and Build Signals

Signals include stable hashing/equality behavior for duplicated obligations, correct cause propagation to derived children, polarity flipping for positive/negative trait predicates, recursion-depth updates for nested obligations, and conservative bound checks returning true only for obligations that must apply modulo regions.
