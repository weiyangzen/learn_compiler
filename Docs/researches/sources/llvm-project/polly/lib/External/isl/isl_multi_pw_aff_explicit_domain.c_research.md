# Research: sources/llvm-project/polly/lib/External/isl/isl_multi_pw_aff_explicit_domain.c

## Purpose
Implements explicit-domain mechanics specific to `isl_multi_pw_aff`.

## Important APIs/Data Structures
Important helpers initialize the domain as a universe set, intersect product explicit domains, test involvement, and insert/drop/move explicit-domain dimensions.

Observed local symbols/macros: isl_multi_pw_aff_init_explicit_domain, isl_multi_pw_aff_involves_explicit_domain_dims, isl_multi_pw_aff_move_explicit_domain_dims.

## Control Flow
The code maps `isl_dim_in` to set dimensions for stored domains, applies COW before edits, and uses set preimage/intersection operations to keep zero-output multi piecewise affine domains precise.

## Dependencies
Direct includes or include-time dependencies visible in this file: included by generated ISL template instantiations; no direct include directives in this fragment.

## Integration Points
These fragments integrate through `isl_multi_macro.h` and are included by concrete ISL type instantiations rather than compiled as standalone translation units. They depend on the core `isl_multi_templ.c` take/restore/COW helpers and on element-type callbacks named through `EL`.

## Risks
The main risks are ownership mistakes with __isl_take/__isl_give values, parameter-space mismatches, and silent template-instantiation regressions because many functions are compiled only through macro expansion for concrete BASE/DOMBASE combinations.

## Test/Build Signals
Build signal comes from compiling Polly's bundled ISL with the concrete template instantiations enabled. Runtime confidence should come from ISL tests that exercise parsing, parameter alignment, domain intersection, arithmetic on multi expressions, and invalid-space error paths.
