# Research: sources/llvm-project/polly/lib/External/isl/isl_multi_macro.h

## Purpose
Defines the macro layer that turns a `BASE` token into concrete `isl_multi_BASE`, element, list, and domain names.

## Important APIs/Data Structures
Important macros include `EL_BASE`, inclusion of `isl_list_macro.h`, `MULTI(BASE)`, and `DOM`.

Observed local symbols/macros: EL_BASE, xMULTI, MULTI, DOM.

## Control Flow
There is no runtime flow; preprocessing establishes the naming convention used by all `isl_multi_*_templ.c` fragments.

## Dependencies
Direct includes or include-time dependencies visible in this file: isl_list_macro.h.

## Integration Points
These fragments integrate through `isl_multi_macro.h` and are included by concrete ISL type instantiations rather than compiled as standalone translation units. They depend on the core `isl_multi_templ.c` take/restore/COW helpers and on element-type callbacks named through `EL`.

## Risks
The main risks are ownership mistakes with __isl_take/__isl_give values, parameter-space mismatches, and silent template-instantiation regressions because many functions are compiled only through macro expansion for concrete BASE/DOMBASE combinations.

## Test/Build Signals
Build signal comes from compiling Polly's bundled ISL with the concrete template instantiations enabled. Runtime confidence should come from ISL tests that exercise parsing, parameter alignment, domain intersection, arithmetic on multi expressions, and invalid-space error paths.
