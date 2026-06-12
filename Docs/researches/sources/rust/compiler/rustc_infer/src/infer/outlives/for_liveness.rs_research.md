# Research: sources/rust/compiler/rustc_infer/src/infer/outlives/for_liveness.rs

## Purpose

This file defines a visitor that finds free regions relevant to liveness computation. It walks types structurally but gives alias types special treatment based on known outlives bounds and alias variances.

## Important APIs/data structures

- `FreeRegionsVisitor<'tcx, OP>` stores `TyCtxt`, `ParamEnv`, and a callback invoked for each relevant free region.
- The `TypeVisitor` implementation customizes `visit_region` and `visit_ty`.
- Alias handling searches item bounds and caller bounds for unique or `'static` outlives evidence.

## Control flow

`visit_region` ignores bound regions and reports all others. `visit_ty` first skips types without free regions. If a type has escaping bound variables, it falls back to structural visiting. For alias types, it collects matching type-outlives bounds from item bounds and the param-env, using either direct no-bound-var matches or `test_type_match::extract_verify_if_eq`. If a `'static` bound is found, no regions need to be visited. If all collected bounds agree on one free region, that region is visited. Otherwise the visitor walks alias arguments except bivariant ones, so uncaptured lifetime parameters are skipped.

## Dependencies

The visitor depends on `rustc_middle::ty` visitor/folding traits, `Unnormalized::skip_norm_wip`, alias variances from `TyCtxt`, `ParamEnv::caller_bounds`, and `test_type_match` plus `VerifyIfEq` for higher-ranked matching.

## Integration points

This module is used by liveness computation to avoid treating every region inside an alias as necessarily captured. It relies on the same outlives-bound matching logic used by region verification, so it integrates with alias item bounds and param-env clauses.

## Risks

Alias handling is intentionally approximate. If bounds are missed, the visitor may recurse structurally and mark more regions live than necessary. If a unique bound is incorrectly accepted, liveness can be under-approximated. The file has a FIXME about alias bounds with escaping bound variables, which are currently handled conservatively by structural recursion.

## Test/build signals

Signals come from borrowck/liveness tests around opaque and projection types, especially aliases with `'static` bounds, unique outlives bounds, bivariant lifetime parameters, and higher-ranked outlives clauses.
