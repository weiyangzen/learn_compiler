# Research: sources/llvm-project/polly/lib/External/isl/isl_multi_insert_domain_templ.c

## Purpose
Instantiates domain-insertion behavior for generated multi types.

## Important APIs/Data Structures
Defines `TYPE=MULTI(BASE)` and includes `isl_insert_domain_templ.c`.

Observed local symbols/macros: TYPE.

## Control Flow
Runtime flow is supplied by the shared template; this fragment selects the multi type and hooks it into the generated API set.

## Dependencies
Direct includes or include-time dependencies visible in this file: isl_multi_macro.h, isl_insert_domain_templ.c.

## Integration Points
These fragments integrate through `isl_multi_macro.h` and are included by concrete ISL type instantiations rather than compiled as standalone translation units. They depend on the core `isl_multi_templ.c` take/restore/COW helpers and on element-type callbacks named through `EL`.

## Risks
The main risks are ownership mistakes with __isl_take/__isl_give values, parameter-space mismatches, and silent template-instantiation regressions because many functions are compiled only through macro expansion for concrete BASE/DOMBASE combinations.

## Test/Build Signals
Build signal comes from compiling Polly's bundled ISL with the concrete template instantiations enabled. Runtime confidence should come from ISL tests that exercise parsing, parameter alignment, domain intersection, arithmetic on multi expressions, and invalid-space error paths.
