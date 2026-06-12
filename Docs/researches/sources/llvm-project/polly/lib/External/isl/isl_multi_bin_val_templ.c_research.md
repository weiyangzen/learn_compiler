# Research: sources/llvm-project/polly/lib/External/isl/isl_multi_bin_val_templ.c

## Purpose
Provides internal elementwise mapping helpers from a single `isl_val` or range-shaped `isl_multi_val` to a multi expression.

## Important APIs/Data Structures
Defines generated `fn_val`, includes range/multi-val compatibility checks, and defines `fn_multi_val`.

Observed local symbols/macros: MULTI, TYPE.

## Control Flow
Each helper loops over output elements, takes the element for in-place-friendly mutation, applies the callback, restores it, then frees the consumed value container.

## Dependencies
Direct includes or include-time dependencies visible in this file: isl_type_check_match_range_multi_val.c.

## Integration Points
These fragments integrate through `isl_multi_macro.h` and are included by concrete ISL type instantiations rather than compiled as standalone translation units. They depend on the core `isl_multi_templ.c` take/restore/COW helpers and on element-type callbacks named through `EL`.

## Risks
The main risks are ownership mistakes with __isl_take/__isl_give values, parameter-space mismatches, and silent template-instantiation regressions because many functions are compiled only through macro expansion for concrete BASE/DOMBASE combinations.

## Test/Build Signals
Build signal comes from compiling Polly's bundled ISL with the concrete template instantiations enabled. Runtime confidence should come from ISL tests that exercise parsing, parameter alignment, domain intersection, arithmetic on multi expressions, and invalid-space error paths.
