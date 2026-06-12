# Research: sources/llvm-project/polly/lib/External/isl/isl_bound.c

## Purpose

`isl_bound.c` computes parameterized lower or upper bounds for piecewise quasi-polynomials and unions of piecewise quasi-polynomials. It dispatches between constant handling, exact affine optimization, range propagation, and Bernstein expansion.

## Important APIs/Data Structures

- `isl_qpolynomial_cst_bound()` constructs a tight bound for expressions independent of set variables.
- `isl_bound_add()` and `isl_bound_add_tight()` accumulate loose and tight `isl_pw_qpolynomial_fold` results in `struct isl_bound`.
- `isl_pw_qpolynomial_fold_bound()` is the core public fold-bound operation and reports whether the final bound is tight.
- `isl_pw_qpolynomial_bound()` wraps a `pw_qpolynomial` into a fold and bounds it.
- `isl_union_pw_qpolynomial_bound()` maps the bound operation over union pieces and combines the results.
- `struct isl_union_bound_data` carries fold type, accumulated union result, and aggregate tightness.

## Control Flow

The main fold path derives the output space after eliminating the original domain variables. If there are no variables or the input fold is zero, it returns a tight reset/zero result. Otherwise it iterates over lifted pieces, makes domains disjoint, and visits each basic set and quasi-polynomial in the fold.

For each guarded quasi-polynomial, bounded affine cases use an exact one-dimensional range construction with lexicographic min/max. Other cases convert quasi-polynomials with integer divisions into polynomial problems over an expanded domain. Wrapped domains are temporarily unwrapped by moving wrapped input dimensions to parameters, computing a bound, and resetting the result space. Equality-compressed domains are bounded in compressed space and then morphed back.

## Dependencies

This file depends on affine/value APIs, private context/map/polynomial structures, options, range bounding (`isl_range.h`), and Bernstein bounding (`isl_bernstein.h`). It also uses morphs, lifted piece iteration, local space transformations, and fold coverage checks from polynomial internals.

## Integration Points

This is the generic bound dispatcher used by isl polynomial APIs. It calls `isl_qpolynomial_bound_on_domain_range()` or `isl_qpolynomial_bound_on_domain_bernstein()` depending on options and boundedness, then returns piecewise fold results suitable for downstream code that needs parameter-only bounds.

## Risks

Tightness tracking is subtle because loose and tight folds are accumulated separately and later compared with `covers`. Wrapped-domain and equality-compression paths temporarily replace `bound->pwf` and `bound->pwf_tight`, so error paths must preserve ownership. Exact affine optimization depends on denominator scaling and integer min/max semantics. Unbounded domains must avoid Bernstein expansion.

## Test/Build Signals

Build signals include successful linkage with range and Bernstein backends. Runtime signals include tight constant and zero bounds, exact affine bounds on bounded sets, fallback to range propagation on unbounded sets, correct results for wrapped relations, and aggregate tightness propagation across union pieces.
