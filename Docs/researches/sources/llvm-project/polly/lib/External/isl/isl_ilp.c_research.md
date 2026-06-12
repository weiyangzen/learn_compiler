# Research: sources/llvm-project/polly/lib/External/isl/isl_ilp.c

## Purpose

`isl_ilp.c` implements integer linear optimization over isl basic sets, sets, piecewise affine expressions, union piecewise affine expressions, and set dimensions. It bridges rational LP solving, integer sampling, binary search over objective values, affine/div alignment, and public `isl_val` min/max APIs.

## Important APIs and Data Structures

- Core solver: `isl_basic_set_solve_ilp()`.
- Affine optimization: `isl_basic_set_opt()`, `isl_set_opt()`, `isl_basic_set_opt_val()`, `isl_basic_set_max_val()`, `isl_set_opt_val()`, `isl_set_min_val()`, and `isl_set_max_val()`.
- Piecewise helpers: private `isl_pw_aff_opt_val()`, generated `isl_pw_aff_min_val()/max_val()`, and generated multi-aff min/max multi-value APIs.
- Union helpers: private `isl_union_pw_aff_opt_val()`, generated union min/max value APIs, `isl_union_set_min_multi_union_pw_aff()`, `isl_multi_union_pw_aff_min_multi_val()`, and `max_multi_val()`.
- Dimension helpers are generated from `isl_ilp_opt_val_templ.c` and exposed as `isl_basic_set_dim_max_val()`, `isl_set_dim_min_val()`, and `isl_set_dim_max_val()`.

## Control Flow

`isl_basic_set_solve_ilp()` rejects parameterized inputs, handles empty sets, projects equalities through `solve_ilp_with_eq()`, negates the objective for maximization, and calls `solve_ilp()`. `solve_ilp()` first tries rational LP; if the rational optimum is integral it returns directly. Otherwise it obtains an initial integer solution through `initial_solution()`, computes a candidate objective interval from the rational bound to the current integer solution, and calls `solve_ilp_search()` to binary search slices constrained by `add_bounds()`.

`isl_basic_set_opt()` validates space and integer affine denominator, merges divs between the set and objective when needed, and delegates to the no-div path. `isl_set_opt()` aligns parameters and optimizes each basic set piece, combining minima or maxima. `convert_lp_result()` maps LP outcomes to `isl_val`: finite values, NaN for empty, and signed infinities for unbounded cases. Piecewise and union APIs initialize to NaN and combine per-piece/per-expression optima with `val_opt()`.

## Dependencies

The file depends on private context, map/set/aff/local-space/mat/val/vec/lp headers, sample generation, equality removal, sequence operations, union sets, and ILP private declarations. It includes the three ILP templates for scalar function values, multi-values, and dimension optimization.

## Integration Points

This file backs public isl optimization APIs used by bounds analysis, schedule reasoning, and generated affine expression evaluation in Polly. `isl_fold.c` also relies on `isl_set_solve_lp()`/optimization style reasoning for fold sign checks, while this file exposes integer-specific optima through `isl/ilp.h`.

## Risks

The solver assumes no parameters in `isl_basic_set_solve_ilp()`, and callers must align or specialize before use. Div merging between constraints and objectives is delicate; incorrect expansion changes objective semantics. Binary search over objective intervals relies on sample generation and finite rational bounds. Return conventions distinguish error, empty, and unbounded through `isl_lp_result` or NaN/infinities, so callers must not collapse them.

## Test and Build Signals

Tests should cover empty, unbounded, bounded integral, bounded non-integral rational optimum, equality-constrained sets, div-containing objectives/sets, multi-basic-set unions, min/max sign handling, piecewise affine domains, union piecewise affine values, and dimension min/max. Build signals include successful template expansion for `isl_pw_aff`, `isl_pw_multi_aff`, `isl_multi_pw_aff`, `isl_union_pw_aff`, `basic_set`, and `set`.
