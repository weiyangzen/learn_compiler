# Research: sources/llvm-project/polly/lib/External/isl/include/isl/ilp.h

## Purpose
`ilp.h` declares optimization APIs for computing minimum and maximum values of affine and piecewise affine objectives over isl sets and union sets. The name reflects integer linear programming style queries over isl domains.

## Important APIs/Data Structures
The APIs return `isl_val *` for scalar optima and `isl_multi_val *` for vector optima. Set/objective functions include `isl_basic_set_max_val`, `isl_set_min_val`, `isl_set_max_val`, and `isl_union_set_min_multi_union_pw_aff`. Piecewise affine functions include min/max for `isl_pw_aff`, `isl_pw_multi_aff`, `isl_multi_pw_aff`, `isl_union_pw_aff`, and `isl_multi_union_pw_aff`. Dimension helpers include `isl_basic_set_dim_max_val`, `isl_set_dim_min_val`, and `isl_set_dim_max_val`.

## Control Flow
Callers pass a set-like domain and an affine-like objective, or pass a piecewise affine object that carries its own domain. Functions that take `__isl_take` consume their argument, while `__isl_keep` functions leave the input owned by the caller. The result is an owned value or multi-value representing the computed bound.

## Dependencies
The header includes `isl/aff_type.h`, `isl/set_type.h`, `isl/union_set_type.h`, `isl/val_type.h`, and `isl/vec.h`. These provide the objective, domain, result, and vector-related type declarations needed by the optimization interface.

## Integration Points
This header connects set/domain representations with affine expression types and scalar/multi-value results. It is a public entry point for clients that need bounds, objective extrema, or dimension extrema before generating code, simplifying domains, or making scheduling decisions.

## Risks
The header does not specify how unbounded, empty, or infeasible cases are represented; callers must consult implementation behavior and handle special `isl_val` states. Ownership varies across APIs, so passing a consumed object and then reusing it would be invalid. Objective and domain spaces must be compatible, and mismatches are likely reported through isl's normal error/null return conventions.

## Test/Build Signals
Tests should cover bounded minima and maxima, empty domains, unbounded objectives, dimension min/max queries, scalar and multi-valued piecewise affine objectives, and ownership behavior for consumed arguments. Build tests should verify exported symbols for the public functions and successful inclusion with only the declared type headers.
