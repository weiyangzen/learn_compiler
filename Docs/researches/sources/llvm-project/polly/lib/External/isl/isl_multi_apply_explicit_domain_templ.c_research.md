# Research: sources/llvm-project/polly/lib/External/isl/isl_multi_apply_explicit_domain_templ.c

## Purpose
Implements the explicit-domain branch for applying set-like constraints to a multi expression.

## Important APIs/Data Structures
Defines generated `apply_domain_*` helper using `get_explicit_domain`, `DOM.is_params`, `fn_domain`, `fn_params`, and `set_explicit_domain`.

Observed local symbols/macros: MULTI.

## Control Flow
It copies/takes the explicit domain, chooses the parameter or concrete-domain callback, stores the transformed domain, and then includes the common apply template.

## Dependencies
Direct includes or include-time dependencies visible in this file: isl_multi_apply_templ.c.

## Integration Points
These fragments integrate through `isl_multi_macro.h` and are included by concrete ISL type instantiations rather than compiled as standalone translation units. They depend on the core `isl_multi_templ.c` take/restore/COW helpers and on element-type callbacks named through `EL`.

## Risks
The main risks are ownership mistakes with __isl_take/__isl_give values, parameter-space mismatches, and silent template-instantiation regressions because many functions are compiled only through macro expansion for concrete BASE/DOMBASE combinations.

## Test/Build Signals
Build signal comes from compiling Polly's bundled ISL with the concrete template instantiations enabled. Runtime confidence should come from ISL tests that exercise parsing, parameter alignment, domain intersection, arithmetic on multi expressions, and invalid-space error paths.
