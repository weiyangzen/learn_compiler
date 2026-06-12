# Research: sources/llvm-project/polly/lib/External/isl/isl_multi_check_domain_templ.c

## Purpose
Provides helpers for checking whether a `DOM` object can be used as the domain of a generated multi expression.

## Important APIs/Data Structures
Defines generated `compatible_domain` and `check_compatible_domain` using `isl_space_has_domain_tuples`.

Observed local symbols/macros: FN.

## Control Flow
It extracts the two spaces, compares tuple compatibility while ignoring parameter order, and raises an invalid-space error on mismatch.

## Dependencies
Direct includes or include-time dependencies visible in this file: isl_multi_macro.h.

## Integration Points
These fragments integrate through `isl_multi_macro.h` and are included by concrete ISL type instantiations rather than compiled as standalone translation units. They depend on the core `isl_multi_templ.c` take/restore/COW helpers and on element-type callbacks named through `EL`.

## Risks
The main risks are ownership mistakes with __isl_take/__isl_give values, parameter-space mismatches, and silent template-instantiation regressions because many functions are compiled only through macro expansion for concrete BASE/DOMBASE combinations.

## Test/Build Signals
Build signal comes from compiling Polly's bundled ISL with the concrete template instantiations enabled. Runtime confidence should come from ISL tests that exercise parsing, parameter alignment, domain intersection, arithmetic on multi expressions, and invalid-space error paths.
