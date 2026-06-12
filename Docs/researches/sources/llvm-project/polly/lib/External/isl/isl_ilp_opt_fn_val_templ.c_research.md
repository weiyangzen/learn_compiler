# Research: sources/llvm-project/polly/lib/External/isl/isl_ilp_opt_fn_val_templ.c

## Purpose

`isl_ilp_opt_fn_val_templ.c` generates public `min_val` and `max_val` wrappers for function-like isl types that already provide an `opt_val` implementation.

## Important APIs and Data Structures

- Requires macro `TYPE`.
- Defines token-pasting macros `FN(TYPE,NAME)`.
- Generates `TYPE_min_val(__isl_take TYPE *f)` and `TYPE_max_val(__isl_take TYPE *f)`.
- Calls generated `TYPE_opt_val(f, max)`.

## Control Flow

Both generated functions are one-line wrappers: minimum passes `max = 0`; maximum passes `max = 1`. Ownership of `f` is transferred to `TYPE_opt_val()`.

## Dependencies

The including file must define `TYPE` and provide `TYPE_opt_val()`. It must also include `isl_val` declarations and the concrete type declarations.

## Integration Points

`isl_ilp.c` instantiates this template for `isl_pw_aff` and `isl_union_pw_aff`, exposing scalar min/max APIs over piecewise affine expressions.

## Risks

The template assumes `TYPE_opt_val()` uses the same ownership and max-flag convention. A mismatched instantiation would compile incorrect public wrappers.

## Test and Build Signals

Build signals are successful expansion for each `TYPE`. Tests should verify that generated min and max wrappers match direct `opt_val(..., 0/1)` behavior, including empty-domain NaN and unbounded infinities.
