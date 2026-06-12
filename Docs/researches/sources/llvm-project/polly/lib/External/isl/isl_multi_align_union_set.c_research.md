# Research: sources/llvm-project/polly/lib/External/isl/isl_multi_align_union_set.c

## Purpose
Specializes parameter alignment between a generated multi expression and `isl_union_set`.

## Important APIs/Data Structures
Defines `SUFFIX=union_set`, `ARG1=MULTI(BASE)`, and `ARG2=isl_union_set` for `isl_align_params_templ.c`.

Observed local symbols/macros: SUFFIX, ARG1, ARG2.

## Control Flow
Compilation expands the shared alignment template for union-set domain operations.

## Dependencies
Direct includes or include-time dependencies visible in this file: isl_align_params_templ.c.

## Integration Points
These fragments integrate through `isl_multi_macro.h` and are included by concrete ISL type instantiations rather than compiled as standalone translation units. They depend on the core `isl_multi_templ.c` take/restore/COW helpers and on element-type callbacks named through `EL`.

## Risks
The main risks are ownership mistakes with __isl_take/__isl_give values, parameter-space mismatches, and silent template-instantiation regressions because many functions are compiled only through macro expansion for concrete BASE/DOMBASE combinations.

## Test/Build Signals
Build signal comes from compiling Polly's bundled ISL with the concrete template instantiations enabled. Runtime confidence should come from ISL tests that exercise parsing, parameter alignment, domain intersection, arithmetic on multi expressions, and invalid-space error paths.
