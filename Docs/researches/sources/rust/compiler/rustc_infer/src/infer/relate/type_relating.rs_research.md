# Research: sources/rust/compiler/rustc_infer/src/infer/relate/type_relating.rs

## Purpose
This file implements the main old-solver type relation used to enforce equality or subtyping between two terms. It compares types, regions, consts, binders, generic arguments, opaque types, and aliases while collecting trait obligations.

## Important APIs/Data Structures
`TypeRelating` carries the `InferCtxt`, `TypeTrace`, `ParamEnv`, `DefineOpaqueTypes` mode, current ambient variance, a list of `PredicateObligations`, and a delayed cache keyed by variance and the pair of related types. `TypeRelating::new` constructs the relation and asserts it is not used with the next trait solver. `into_obligations` returns generated obligations. The `PredicateEmittingRelation` implementation registers predicates, goals, and alias-relate predicates.

## Control Flow
`tys` first handles exact equality and shallow resolution, then uses the cache to avoid redundant work. Two type variables under covariance or contravariance produce `Subtype` obligations; under invariance they are equated. One type variable is instantiated through `InferCtxt::instantiate_ty_var`. Local opaque types may be structurally combined or passed to `handle_opaque_type` depending on definition mode. Otherwise, structural combination is delegated to `super_combine_tys`. `regions` emits subregion or equality constraints based on variance. `consts` delegates to `super_combine_consts`. `binders` handles no-bound cases directly, and otherwise uses `enter_forall` plus fresh vars to implement higher-ranked subtype and equality rules.

## Dependencies
The file depends on `rustc_middle::ty::relate` helpers, `InferCtxt`, region constraints, opaque type handling, and trait obligation types. It uses `Goal` for next-stage obligations emitted by opaque or alias handling even though the relation itself is old-solver-only.

## Integration Points
This relation is constructed by inference APIs such as equality and subtyping operations. Its obligations are returned to fulfillment contexts, and its region constraints feed region solving and leak checking.

## Risks
Caching intentionally ignores inference-state changes and may delay progress to later fulfillment loops. Higher-ranked equality is two-pass and sensitive to universe leaks. Opaque type definition mode must be correct, otherwise the relation can either underconstrain or overconstrain hidden types.

## Test/Build Signals
Signals include subtype/equality UI tests, associated type and alias tests, opaque type tests, HRTB tests, and compiler bootstrap. Because `new` asserts against the next trait solver, next-solver coverage should exercise different relation paths.
