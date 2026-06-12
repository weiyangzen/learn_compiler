# Research: sources/llvm-project/polly/lib/External/isl/isl_multi_un_op_templ.c

## Purpose
Defines a reusable unary-operation framework for generated multi expressions.

## Important APIs/Data Structures
Important data is generated `un_op_control`, holding optional `fn_space` and required `fn_el` callbacks; the helper is generated `un_op`.

Observed local symbols/macros: MULTI.

## Control Flow
The helper loops over all elements, applies the element callback through take/restore, then optionally transforms the multi space through take/restore-space.

## Dependencies
Direct includes or include-time dependencies visible in this file: isl_multi_macro.h.

## Integration Points
These fragments integrate through `isl_multi_macro.h` and are included by concrete ISL type instantiations rather than compiled as standalone translation units. They depend on the core `isl_multi_templ.c` take/restore/COW helpers and on element-type callbacks named through `EL`.

## Risks
The main risks are ownership mistakes with __isl_take/__isl_give values, parameter-space mismatches, and silent template-instantiation regressions because many functions are compiled only through macro expansion for concrete BASE/DOMBASE combinations.

## Test/Build Signals
Build signal comes from compiling Polly's bundled ISL with the concrete template instantiations enabled. Runtime confidence should come from ISL tests that exercise parsing, parameter alignment, domain intersection, arithmetic on multi expressions, and invalid-space error paths.
