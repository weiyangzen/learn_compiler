# Research: sources/llvm-project/polly/lib/External/isl/isl_bernstein.c

## Purpose

`isl_bernstein.c` computes parametric polynomial bounds over bounded basic sets using Bernstein expansion. It is one of the bounding backends used by `isl_bound.c` when the input domain is bounded and the user option selects Bernstein-based bounding.

## Important APIs/Data Structures

- `isl_qpolynomial_bound_on_domain_bernstein()` is the exported entry point; it adds a Bernstein-derived piecewise fold to an `isl_bound`.
- `struct bernstein_data` carries the fold type, polynomial, tightness tracking, current cell, and accumulated loose/tight `isl_pw_qpolynomial_fold` results.
- `vertex_is_integral()` and `is_tight()` identify coefficients that are exact bounds because they correspond to integral vertices.
- `bernstein_coefficients_base()`, `bernstein_coefficients_recursive()`, `bernstein_coefficients_factors()`, and `bernstein_coefficients_full_recursive()` implement the different expansion strategies.
- `extract_coefficients()` walks multi-degree selections and folds Bernstein coefficients into loose or tight result folds.

## Control Flow

The public entry point inspects the number of set dimensions and the `bernstein_recurse` option. It either applies the base algorithm to the whole polytope, factors the domain and recursively bounds factors, or recursively bounds one dimension at a time.

The base path handles zero-dimensional or constant polynomials as constant bounds. Otherwise it homogenizes the polynomial, computes parametric vertices, iterates over disjoint vertex chambers, substitutes barycentric coordinates into the polynomial, extracts Bernstein coefficients, and separates coefficients known to be tight. At the end it checks whether the tight fold covers the loose fold; if so only the tight result is returned.

## Dependencies

This file depends on isl context/options, private map/set structures, sequence helpers, morphs, factorization, vertices, polynomial internals, vectors, and `isl_bound.h`. It relies heavily on vertex chamber enumeration from `isl_vertices_private.h` and polynomial manipulation APIs such as homogenization, substitution, coefficient extraction, and domain morphing.

## Integration Points

`isl_bound.c` calls `isl_qpolynomial_bound_on_domain_bernstein()` from `compressed_guarded_poly_bound()` when a bounded domain is being processed with Bernstein bounding enabled. Results are accumulated through `isl_bound_add()` or `isl_bound_add_tight()`, so this file plugs directly into the general piecewise quasi-polynomial bound pipeline.

## Risks

The implementation mutates equality rows while computing vertex coordinates and status checks, so every sign change must be balanced. Tightness is only sound when selected Bernstein coefficients map to integral vertices. Recursive factorization and interval recursion move dimensions between parameters and inputs, making space consistency critical. Memory ownership is dense: cells, substitutions, folds, and polynomial copies are all transferred through callback paths.

## Test/Build Signals

Build signals include successful compilation with Bernstein, factorization, vertices, and polynomial internals enabled. Behavioral signals include correct min/max bounds on bounded polynomial domains, tight results for constant and integral-vertex cases, agreement between full and recursive expansion options, and no leaks or double frees on vertex enumeration errors.
