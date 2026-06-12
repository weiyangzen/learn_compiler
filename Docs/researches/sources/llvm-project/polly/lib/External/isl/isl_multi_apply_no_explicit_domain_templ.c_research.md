# Research: sources/llvm-project/polly/lib/External/isl/isl_multi_apply_no_explicit_domain_templ.c

## Purpose
Provides the no-explicit-domain counterpart required by the common apply template.

## Important APIs/Data Structures
Defines a generated `apply_domain_*` helper that only frees the unused domain and returns the multi unchanged.

Observed local symbols/macros: MULTI.

## Control Flow
The helper is documented as unreachable for no-domain types; normal control flow falls through to elementwise application from the included common template.

## Dependencies
Direct includes or include-time dependencies visible in this file: isl_multi_apply_templ.c.

## Integration Points
These fragments integrate through `isl_multi_macro.h` and are included by concrete ISL type instantiations rather than compiled as standalone translation units. They depend on the core `isl_multi_templ.c` take/restore/COW helpers and on element-type callbacks named through `EL`.

## Risks
The main risks are ownership mistakes with __isl_take/__isl_give values, parameter-space mismatches, and silent template-instantiation regressions because many functions are compiled only through macro expansion for concrete BASE/DOMBASE combinations.

## Test/Build Signals
Build signal comes from compiling Polly's bundled ISL with the concrete template instantiations enabled. Runtime confidence should come from ISL tests that exercise parsing, parameter alignment, domain intersection, arithmetic on multi expressions, and invalid-space error paths.
