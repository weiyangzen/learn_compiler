# Research: sources/llvm-project/polly/lib/External/isl/isl_multi_apply_union_set_explicit_domain_templ.c

## Purpose
Instantiates explicit-domain apply logic for an `isl_union_set` argument.

## Important APIs/Data Structures
Sets `APPLY_DOMBASE=union_set` and `APPLY_DOM=isl_union_set` for the explicit-domain apply template.

Observed local symbols/macros: APPLY_DOMBASE, APPLY_DOM.

## Control Flow
Control flow is macro-only; the included template chooses parameter versus union-domain transformation when the explicit domain is present.

## Dependencies
Direct includes or include-time dependencies visible in this file: isl_multi_apply_explicit_domain_templ.c.

## Integration Points
These fragments integrate through `isl_multi_macro.h` and are included by concrete ISL type instantiations rather than compiled as standalone translation units. They depend on the core `isl_multi_templ.c` take/restore/COW helpers and on element-type callbacks named through `EL`.

## Risks
The main risks are ownership mistakes with __isl_take/__isl_give values, parameter-space mismatches, and silent template-instantiation regressions because many functions are compiled only through macro expansion for concrete BASE/DOMBASE combinations.

## Test/Build Signals
Build signal comes from compiling Polly's bundled ISL with the concrete template instantiations enabled. Runtime confidence should come from ISL tests that exercise parsing, parameter alignment, domain intersection, arithmetic on multi expressions, and invalid-space error paths.
