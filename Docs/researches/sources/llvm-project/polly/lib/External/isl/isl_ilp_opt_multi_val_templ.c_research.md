# Research: sources/llvm-project/polly/lib/External/isl/isl_ilp_opt_multi_val_templ.c

## Purpose

`isl_ilp_opt_multi_val_templ.c` generates min/max multi-value APIs for multi-output affine-like isl types whose individual outputs can be extracted as `isl_pw_aff`.

## Important APIs and Data Structures

- Requires macro `TYPE`.
- Generates private `TYPE_opt_multi_val(__isl_take TYPE *f, int max)`.
- Generates public `TYPE_min_multi_val()` and `TYPE_max_multi_val()`.
- Uses `TYPE_dim()`, `TYPE_get_space()`, `TYPE_get_pw_aff()`, `TYPE_free()`, `isl_pw_aff_opt_val()`, and `isl_multi_val_set_val()`.

## Control Flow

The generated optimizer gets the number of output dimensions, creates a parameter-free range `isl_multi_val` initialized to zero, iterates over each output position, extracts that output as a piecewise affine expression, computes its scalar optimum with `isl_pw_aff_opt_val()`, stores it into the multi-value, frees the source object, and returns the result.

## Dependencies

The including file must provide the concrete multi-affine API, `isl_pw_aff_opt_val()`, `isl_multi_val`, and space operations. `isl_ilp.c` instantiates it for `isl_pw_multi_aff` and `isl_multi_pw_aff`.

## Integration Points

Generated functions expose vector-valued min/max summaries of multi-affine expressions. They are used by callers that need independent extrema for each output coordinate rather than a lexicographic or joint optimum.

## Risks

Each output is optimized independently over the expression's domain, so the returned tuple may not be attained by a single domain point. The result drops parameters from the range space. Error handling depends on freeing `f` when dimension queries fail.

## Test and Build Signals

Tests should verify per-coordinate min/max, behavior on empty domains, unbounded coordinates, parameterized spaces with dropped params in the result, and ownership cleanup on extraction or optimization errors.
