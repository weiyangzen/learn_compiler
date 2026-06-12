# Research: sources/llvm-project/polly/lib/External/isl/isl_domain_factor_templ.c

## Purpose

`isl_domain_factor_templ.c` is a template fragment for generated affine-like object types whose domains may be products. It implements operations that project a function on domain `[A -> B]` down to domain `A` when the expression does not depend on `B`.

## Important APIs and Data Structures

- Generated public API: `<TYPE>_domain_factor_domain()`.
- Internal generated helpers: `<TYPE>_drop_domain()` and `<TYPE>_check_domain_product()`.
- Required generated methods include `involves_dims`, `drop_dims`, `domain_is_product`, `get_ctx`, `get_domain_space`, `reset_domain_space`, and `free`.
- Uses `isl_space_factor_domain()` and `isl_dim_in`/`isl_dim_set` dimension kinds.

## Control Flow

The generated function first checks that the domain is a product. It obtains the domain space, computes the factored domain space, determines how many original domain dimensions belong to the retained factor, verifies the dropped factor is not referenced by the expression, drops those dimensions, and resets the object domain space to the factored space.

## Dependencies

The template depends on includers defining `TYPE` and compatible generated methods. It also depends on ISL space factoring and dimension-count APIs.

## Integration Points

This code is shared by affine expression families that support product-domain operations. It keeps expression objects consistent with space transformations performed by map/set product factoring.

## Risks

Dropping dimensions is only valid if the expression does not involve them; the helper enforces this and reports `isl_error_invalid`. Incorrect `TYPE` macro bindings or inconsistent generated methods can break ownership/error paths. Dimension-count failures free the input object.

## Test and Build Signals

Build signals include successful template expansion for each generated type. Runtime signals include rejecting non-product domains, rejecting expressions involving the dropped factor, preserving expressions independent of the second factor, and returning objects with the reset factored domain space.
