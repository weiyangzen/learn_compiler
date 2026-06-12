# Research: sources/llvm-project/polly/lib/External/isl/isl_multi_templ.h

## Purpose
Declares core generated `isl_multi_*` entry points that are needed across template fragments.

## Important APIs/Data Structures
Declarations include generated allocation, `peek_space`, and non-trivial-domain checks, with macro-generated names from `isl_multi_macro.h`.

Observed local symbols/macros: MULTI, FN(MULTI(BASE),peek_space).

## Control Flow
No runtime flow is present; the header supplies cross-fragment prototypes so separately included template pieces can call the core functions.

## Dependencies
Direct includes or include-time dependencies visible in this file: isl/space.h, isl_multi_macro.h.

## Integration Points
These fragments integrate through `isl_multi_macro.h` and are included by concrete ISL type instantiations rather than compiled as standalone translation units. They depend on the core `isl_multi_templ.c` take/restore/COW helpers and on element-type callbacks named through `EL`.

## Risks
The main risks are ownership mistakes with __isl_take/__isl_give values, parameter-space mismatches, and silent template-instantiation regressions because many functions are compiled only through macro expansion for concrete BASE/DOMBASE combinations.

## Test/Build Signals
Build signal comes from compiling Polly's bundled ISL with the concrete template instantiations enabled. Runtime confidence should come from ISL tests that exercise parsing, parameter alignment, domain intersection, arithmetic on multi expressions, and invalid-space error paths.
