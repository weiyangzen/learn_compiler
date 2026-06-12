# Research: sources/rust/compiler/rustc_middle/src/ty/inhabitedness/inhabited_predicate.rs

## Purpose

`inhabited_predicate.rs` defines the symbolic predicate language used to decide whether a Rust type is inhabited in a particular typing environment and visibility context. It keeps inhabitedness lazy enough to account for const array lengths, generic parameters, local opaque types, and private uninhabited fields.

## Important APIs and Data Structures

- `InhabitedPredicate<'tcx>` is the core enum: `True`, `False`, `ConstIsZero`, `NotInModule`, `GenericType`, `OpaqueType`, `And`, and `Or`.
- `apply`, `apply_revealing_opaque`, `apply_any_module`, and `apply_ignore_module` evaluate predicates under different visibility and opaque-type assumptions.
- `and`, `or`, `all`, and `any` construct predicates while simplifying obvious identities and duplicates.
- `instantiate` substitutes generic arguments into `GenericType` predicates.
- `try_and` and `try_or` provide short-circuiting evaluation helpers that preserve fallible module-visibility checks.

## Control Flow

Evaluation enters through one of the public `apply*` methods and delegates to `apply_inner`. `apply_inner` pattern matches on the predicate, evaluates constants with `try_to_target_usize`, asks the caller whether a `DefId` is in scope for `NotInModule`, normalizes `GenericType` predicates in the supplied `TypingEnv`, and optionally reveals `OpaqueType` keys through a callback.

Recursive evaluation tracks visited types in `eval_stack` to recover from cycles that later layout or type checking will reject. Boolean nodes call `try_and` and `try_or`, which short-circuit `False` and `True` respectively. Predicate construction flows through `reduce_and` and `reduce_or`, which collapse identities, duplicate const/module/type predicates, nested conjunctions/disjunctions, and related module visibility predicates using `tcx.is_descendant_of`.

## Dependencies

The file depends on `TyCtxt`, `TypingEnv`, `Ty`, `DefId`, `OpaqueTypeKey`, `GenericArgsRef`, `Unnormalized`, const evaluation through `try_to_target_usize`, region-erasing normalization through `try_normalize_erasing_regions`, arena allocation for binary predicate nodes, and `SmallVec` for cycle detection.

## Integration Points

The enum is re-exported by `ty::inhabitedness::mod.rs` and produced by `Ty::inhabited_predicate` and inhabitedness queries. Pattern usefulness, exhaustiveness, layout-sensitive checks, and visibility-sensitive uninhabitedness checks use the public `apply*` methods to decide whether an otherwise uninhabited type is visible from a module. Opaque-type handling integrates with local opaque reveal logic by accepting a callback instead of hard-coding the reveal source.

## Risks

The conservative fallbacks are semantically important: unresolved generic and opaque cases are treated as inhabited to avoid false uninhabitedness. Incorrect simplification in `reduce_and` or `reduce_or` could invert module-visibility logic. Missing cycle detection would expose recursive type or opaque definitions as compiler stack overflows or ICEs. Const predicates must preserve the special case that arrays of uninhabited elements are inhabited when length is zero.

## Test and Build Signals

Useful signals include successful compilation of pattern-exhaustiveness tests involving private uninhabited fields, arrays with const lengths, recursive generic projections, and local opaque types. Debug traces from the `instrument` annotations can confirm predicate evaluation paths. Build failures around `InhabitedPredicate::instantiate`, normalization errors, or arena allocation of binary predicates would indicate integration regressions.
