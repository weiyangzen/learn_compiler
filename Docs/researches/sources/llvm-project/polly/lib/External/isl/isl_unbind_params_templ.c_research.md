# Research: sources/llvm-project/polly/lib/External/isl/isl_unbind_params_templ.c

## Purpose
This template generates a function that reinterprets selected parameters of a function as inserted domain dimensions. It is used for functions defined over parameter domains.

## Important APIs/Data Structures
Macro `TYPE` selects the function-like isl type. The generated `FN(TYPE,unbind_params_insert_domain)` takes the object and an `isl_multi_id *domain`, retrieves the domain space, checks `isl_space_is_params`, builds an `isl_reordering` with `isl_reordering_unbind_params_insert_domain`, and applies `FN(TYPE,realign_domain)`.

## Control Flow
The function obtains the domain space, validates that the domain is parameter-only, frees `domain` on validation failure, constructs a reordering, frees temporary space and ids, and returns the realigned object.

## Dependencies
It depends on `isl_space`, `isl_multi_id`, `isl_reordering`, generated domain-space and realign APIs, and `isl_die` for invalid non-parameter domains.

## Integration Points
This template supports generated APIs that convert parameterized expressions into domain-dependent expressions when parameter identifiers match provided domain dimensions.

## Risks
Ownership is delicate: `domain` must be freed on both normal and error paths, while the object is consumed by `realign_domain`. Incorrect space validation could reinterpret non-parameter dimensions and corrupt expression semantics.

## Test/Build Signals
Expected tests should cover successful unbinding from parameter domains and invalid errors when the input already has a non-parameter domain.
