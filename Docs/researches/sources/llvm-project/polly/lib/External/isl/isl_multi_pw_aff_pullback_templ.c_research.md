# Research: sources/llvm-project/polly/lib/External/isl/isl_multi_pw_aff_pullback_templ.c

## Purpose
Computes pullbacks of `isl_multi_pw_aff` by generated function types.

## Important APIs/Data Structures
Exports generated `isl_multi_pw_aff_pullback_BASE`; aligns parameters against the function argument and uses `isl_pw_aff_pullback_BASE` for each element.

Observed local symbols/macros: xCAT, CAT, TYPE, xFN, FN, SUFFIX, ARG1, ARG2, FN(isl_multi_pw_aff_pullback,BASE).

## Control Flow
It builds the joined result space, COWs the multi, transforms each piecewise affine output, preimages the explicit domain when present, restores the new space, and frees the consumed function.

## Dependencies
Direct includes or include-time dependencies visible in this file: isl_align_params_templ.c.

## Integration Points
These fragments integrate through `isl_multi_macro.h` and are included by concrete ISL type instantiations rather than compiled as standalone translation units. They depend on the core `isl_multi_templ.c` take/restore/COW helpers and on element-type callbacks named through `EL`.

## Risks
The main risks are ownership mistakes with __isl_take/__isl_give values, parameter-space mismatches, and silent template-instantiation regressions because many functions are compiled only through macro expansion for concrete BASE/DOMBASE combinations.

## Test/Build Signals
Build signal comes from compiling Polly's bundled ISL with the concrete template instantiations enabled. Runtime confidence should come from ISL tests that exercise parsing, parameter alignment, domain intersection, arithmetic on multi expressions, and invalid-space error paths.
