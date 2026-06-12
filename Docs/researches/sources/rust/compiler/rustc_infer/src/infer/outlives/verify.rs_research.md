# Research: sources/rust/compiler/rustc_infer/src/infer/outlives/verify.rs

## Purpose

This file computes `VerifyBound` evidence for generic and alias outlives checks. It answers questions like "what known bounds can prove this parameter, placeholder, or alias type outlives a region?"

## Important APIs/data structures

- `VerifyBoundCx<'cx, 'tcx>` stores `TyCtxt`, `RegionBoundPairs`, an optional implicit region bound, and caller type-outlives bounds.
- `param_or_placeholder_bound` returns a `VerifyBound` for type parameters and placeholder types.
- `approx_declared_bounds_from_env` finds environment bounds for aliases using erased-region matching.
- `alias_bound` combines environment bounds, definition bounds, and recursive component bounds for aliases.

## Control flow

For params/placeholders, the context gathers declared bounds from caller bounds and region-bound pairs. A higher-ranked bound that proves the type outlives any lifetime yields an all-bounds-empty success. Otherwise explicit bounds and the optional implicit body bound become `OutlivedBy` checks. If no bounds exist, the fallback is `IsEmpty`.

For aliases, the context gathers approximate environment bounds and converts exact matches into `OutlivedBy`, while inexact applicable bounds become `IfEq`. It also pulls declared bounds from the alias definition and recursively computes bounds from alias components. Component bounds are combined as all-required when multiple nontrivial components are present.

## Dependencies

This module depends on `RegionBoundPairs`, `GenericKind`, `VerifyBound`, `VerifyIfEq`, `test_type_match::can_match_erased_ty`, and `rustc_middle::ty::outlives` helpers such as `compute_alias_components_recursive`.

## Integration points

`TypeOutlives` uses `VerifyBoundCx` when lowering param, placeholder, and alias components. The produced `VerifyBound`s are stored in region constraint data and later evaluated by lexical region resolution or NLL conversion paths.

## Risks

Alias environment matching is both over- and under-approximated because regions are erased and structural equality is used. Missing a bound can produce false errors; accepting an approximate bound requires later `IfEq` verification. Unresolved inference variables in components produce delayed bugs and a never-holds bound, so callers should avoid reaching this phase with unresolved types.

## Test/build signals

Signals include generic type outlives tests, projection/alias outlives tests, implied-bound tests from well-formed function signatures, and higher-ranked caller-bound tests.
