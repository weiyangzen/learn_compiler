# Research: sources/rust/compiler/rustc_ty_utils/src/ty.rs

## Purpose

`ty.rs` provides miscellaneous type-system queries for sizedness constraints, defaultness, parameter environments, typing environments, asyncness, unsizing parameters, and whether a trait impl self type is guaranteed unsized.

## Important APIs and Data Structures

- Providers include `asyncness`, `adt_sizedness_constraint`, `param_env`, `typing_env_normalized_for_post_analysis`, `defaultness`, `unsizing_params_for_adt`, and `impl_self_is_guaranteed_unsized`.
- `sizedness_constraint_for_ty` computes the tail type that must satisfy `Sized` or `MetaSized`.
- `ImplTraitInTraitFinder` injects RPITIT projection normalization assumptions into default trait method param envs.
- `unsizing_params_for_adt` returns a `DenseBitSet<u32>`.

## Control Flow

Sizedness walks a type and returns `None` when the type is known to satisfy the sizedness trait, or a constraining tail type when not. `adt_sizedness_constraint` first ensures representability, then checks the last struct field and suppresses the constraint if an explicit sizedness predicate already proves it.

`param_env` instantiates predicates, optionally augments default trait methods with RPITIT projection predicates discovered by `ImplTraitInTraitFinder`, adds conditionally-const host-effect clauses, builds an unnormalized param env, and normalizes it through trait selection. `asyncness` reads the HIR function header. `unsizing_params_for_adt` finds type/const params occurring in the tail field but removes those also used in prefix fields. `impl_self_is_guaranteed_unsized` normalizes an impl self type and inspects its struct tail.

## Dependencies

The module depends on HIR, `TyCtxt` type and predicate queries, representability checks, trait selection normalization, inference contexts, region folding, type visitors, `DenseBitSet`, and RPITIT metadata.

## Integration Points

These providers feed core type checking, trait solving, layout, unsizing/coercion logic, async function handling, specialization/defaultness handling, and post-analysis typing environments.

## Risks

Sizedness constraints are tied to struct tails and must not run before representability is known. Param-env normalization can surface errors while constructing environments. RPITIT predicate injection shifts bound regions and must preserve binder depth correctly. Unsizing parameter detection is conservative and removes params used outside the tail. Ambiguity in `impl_self_is_guaranteed_unsized` normalization is ignored.

## Test and Build Signals

Signals include tests for DST tails, `MetaSized`/`Sized`, explicit sized bounds suppressing constraints, default trait methods returning RPITITs, conditionally const trait methods, unsizing coercions involving generic tail fields, asyncness queries, and trait impls for unsized self types.
