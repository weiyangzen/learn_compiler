# Research: sources/llvm-project/polly/lib/External/isl/isl_multi_domain_templ.c

## Purpose
Computes the domain set of a generated multi expression.

## Important APIs/Data Structures
Exports generated `domain`; uses `EL.domain`, `DOM.intersect`, and explicit-domain helpers.

Observed local symbols/macros: FN(MULTI(BASE),domain).

## Control Flow
For non-empty multis it starts from the first element domain and intersects subsequent element domains after parameter alignment; for explicit-domain zero-output cases it returns the stored domain.

## Dependencies
Direct includes or include-time dependencies visible in this file: isl/set.h, isl_multi_macro.h.

## Integration Points
These fragments integrate through `isl_multi_macro.h` and are included by concrete ISL type instantiations rather than compiled as standalone translation units. They depend on the core `isl_multi_templ.c` take/restore/COW helpers and on element-type callbacks named through `EL`.

## Risks
The main risks are ownership mistakes with __isl_take/__isl_give values, parameter-space mismatches, and silent template-instantiation regressions because many functions are compiled only through macro expansion for concrete BASE/DOMBASE combinations.

## Test/Build Signals
Build signal comes from compiling Polly's bundled ISL with the concrete template instantiations enabled. Runtime confidence should come from ISL tests that exercise parsing, parameter alignment, domain intersection, arithmetic on multi expressions, and invalid-space error paths.
