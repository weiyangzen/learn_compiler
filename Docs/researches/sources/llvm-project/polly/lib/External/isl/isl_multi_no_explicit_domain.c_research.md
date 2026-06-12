# Research: sources/llvm-project/polly/lib/External/isl/isl_multi_no_explicit_domain.c

## Purpose
Provides stub explicit-domain hooks for multi expression types that can never carry an explicit domain.

## Important APIs/Data Structures
Important helpers report no explicit domain, no-op initialization/intersection/copy/alignment/reset/dim edits, and successful equality/check stubs.

Observed local symbols/macros: FN, MULTI.

## Control Flow
Control flow is intentionally trivial: unused domain arguments are freed where necessary and the original multi is returned unchanged.

## Dependencies
Direct includes or include-time dependencies visible in this file: isl/space.h, isl_multi_macro.h.

## Integration Points
These fragments integrate through `isl_multi_macro.h` and are included by concrete ISL type instantiations rather than compiled as standalone translation units. They depend on the core `isl_multi_templ.c` take/restore/COW helpers and on element-type callbacks named through `EL`.

## Risks
The main risks are ownership mistakes with __isl_take/__isl_give values, parameter-space mismatches, and silent template-instantiation regressions because many functions are compiled only through macro expansion for concrete BASE/DOMBASE combinations.

## Test/Build Signals
Build signal comes from compiling Polly's bundled ISL with the concrete template instantiations enabled. Runtime confidence should come from ISL tests that exercise parsing, parameter alignment, domain intersection, arithmetic on multi expressions, and invalid-space error paths.
