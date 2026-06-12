# Research: sources/rust/compiler/rustc_infer/src/infer/relate/lattice.rs

## Purpose
This file implements lattice operations over types for greatest lower bound and least upper bound computations. These operations are used when the compiler must compute a common subtype or supertype during inference and coercion.

## Important APIs/Data Structures
`LatticeOpKind` distinguishes `Glb` and `Lub` and can invert under contravariance. `LatticeOp` is a `TypeRelation` carrying the inference context, type trace, parameter environment, current operation kind, and emitted predicate obligations. `relate_bound` constrains a fresh type variable to represent the computed lattice result.

## Control Flow
`LatticeOp::tys` shallow-resolves both inputs. If either input is an inference variable, it creates a fresh type variable and relates that variable to both inputs in an order chosen to make coercion progress eagerly. Matching local opaque types are combined structurally; local opaque/non-opaque pairs in the old solver path are handled through `handle_opaque_type`. Other types are delegated to `super_combine_tys`. Region lattice operations intentionally use the opposite region helper: type GLB uses region LUB, and type LUB uses region GLB, matching reference subtyping behavior. Invariant arguments are related by equality, contravariant positions invert the lattice kind, and higher-ranked binders fall back to invariance if escaping bound variables are present.

## Dependencies
The file depends on `rustc_middle::ty::relate` combination helpers, `InferCtxt::at` equality/subtyping APIs, opaque type handling, region constraints, and trait obligations. It implements `PredicateEmittingRelation` so alias and opaque-type goals can be recorded.

## Integration Points
This relation is the engine behind inference APIs that compute `lub` and `glb` results. Its obligations are returned to callers for fulfillment, and its region operations populate `RegionConstraintCollector`.

## Risks
The file contains a FIXME that bivariant handling is not fully correct. Higher-ranked GLB/LUB is deliberately conservative. Incorrect fresh-variable ordering can delay or break coercion inference expectations.

## Test/Build Signals
Useful signals include coercion LUB tests, match/if branch type inference, opaque type relation tests, higher-ranked binder relation tests, and full compiler bootstrap. There are no direct unit tests in this file.
