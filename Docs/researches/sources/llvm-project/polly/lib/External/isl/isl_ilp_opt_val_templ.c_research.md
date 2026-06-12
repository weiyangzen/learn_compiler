# Research: sources/llvm-project/polly/lib/External/isl/isl_ilp_opt_val_templ.c

## Purpose

`isl_ilp_opt_val_templ.c` generates dimension min/max helpers for set-like isl types.

## Important APIs and Data Structures

- Requires macro `BASE`, from which `TYPE` becomes `isl_BASE`.
- Generates private `isl_BASE_dim_opt_val(__isl_take isl_BASE *set, int max, int pos)`.
- Uses generated methods `isl_BASE_check_range()`, `isl_BASE_get_space()`, `isl_BASE_opt_val()`, and `isl_BASE_free()`.
- Builds an objective with `isl_local_space_from_space()` and `isl_aff_var_on_domain()`.

## Control Flow

The generated function validates that `pos` is a valid set dimension, creates an affine objective selecting that dimension, calls the type's `opt_val()` with the requested min/max flag, frees the objective and consumed set, and returns the resulting `isl_val`. On validation failure it frees the set and returns `NULL`.

## Dependencies

The including file must provide the set-like type API and affine/local-space support. `isl_ilp.c` instantiates it for `basic_set` and `set`.

## Integration Points

The generated helper underlies public dimension-bound APIs such as `isl_basic_set_dim_max_val()`, `isl_set_dim_min_val()`, and `isl_set_dim_max_val()`.

## Risks

The helper optimizes a dimension independently of parameters and other dimensions according to the underlying `opt_val()` semantics. Range validation must match the concrete type's dimension layout; wrong `BASE` instantiation produces incorrect symbol names or behavior.

## Test and Build Signals

Tests should cover valid and invalid dimension positions, empty sets returning NaN, unbounded dimensions returning signed infinity, bounded dimensions returning exact integer values, and both basic-set and set instantiations.
