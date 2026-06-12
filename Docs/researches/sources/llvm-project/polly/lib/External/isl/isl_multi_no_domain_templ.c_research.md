# Research: sources/llvm-project/polly/lib/External/isl/isl_multi_no_domain_templ.c

## Purpose
Provides adapter functions for element types that do not naturally expose a domain in the way generic multi code expects.

## Important APIs/Data Structures
Defines static element helpers for dropping dimensions, getting/resetting spaces, aligning parameters, realigning domains, matching parameters, and checking domain space.

Observed local symbols/macros: FN.

## Control Flow
These wrappers translate generic multi operations into operations on the element space/local space, letting the main template use one set of callbacks.

## Dependencies
Direct includes or include-time dependencies visible in this file: isl/space.h, isl/local_space.h, isl_reordering.h, isl_multi_macro.h.

## Integration Points
These fragments integrate through `isl_multi_macro.h` and are included by concrete ISL type instantiations rather than compiled as standalone translation units. They depend on the core `isl_multi_templ.c` take/restore/COW helpers and on element-type callbacks named through `EL`.

## Risks
The main risks are ownership mistakes with __isl_take/__isl_give values, parameter-space mismatches, and silent template-instantiation regressions because many functions are compiled only through macro expansion for concrete BASE/DOMBASE combinations.

## Test/Build Signals
Build signal comes from compiling Polly's bundled ISL with the concrete template instantiations enabled. Runtime confidence should come from ISL tests that exercise parsing, parameter alignment, domain intersection, arithmetic on multi expressions, and invalid-space error paths.
