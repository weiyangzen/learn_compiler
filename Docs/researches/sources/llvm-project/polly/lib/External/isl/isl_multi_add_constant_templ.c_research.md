# Research: sources/llvm-project/polly/lib/External/isl/isl_multi_add_constant_templ.c

## Purpose
Adds scalar or per-output constants to all element expressions of a generated `isl_multi_*` type.

## Important APIs/Data Structures
Exports generated `add_constant_val` and `add_constant_multi_val`; uses `isl_val`, `isl_multi_val`, `fn_val`, `fn_multi_val`, and `EL.add_constant_val`.

Observed local symbols/macros: template macros and include-time declarations.

## Control Flow
Checks whether the value or multi-value is zero to return the original object cheaply; otherwise delegates elementwise mapping and centralizes cleanup on errors.

## Dependencies
Direct includes or include-time dependencies visible in this file: isl_multi_macro.h.

## Integration Points
These fragments integrate through `isl_multi_macro.h` and are included by concrete ISL type instantiations rather than compiled as standalone translation units. They depend on the core `isl_multi_templ.c` take/restore/COW helpers and on element-type callbacks named through `EL`.

## Risks
The main risks are ownership mistakes with __isl_take/__isl_give values, parameter-space mismatches, and silent template-instantiation regressions because many functions are compiled only through macro expansion for concrete BASE/DOMBASE combinations.

## Test/Build Signals
Build signal comes from compiling Polly's bundled ISL with the concrete template instantiations enabled. Runtime confidence should come from ISL tests that exercise parsing, parameter alignment, domain intersection, arithmetic on multi expressions, and invalid-space error paths.
