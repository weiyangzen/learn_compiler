# Research: sources/llvm-project/polly/lib/External/isl/isl_multi_zero_templ.c

## Purpose
Constructs a zero-valued generated multi expression over a given space.

## Important APIs/Data Structures
Exports generated `zero` and includes the space wrapper template. It uses `isl_local_space_from_space` and `EL.zero_on_domain`.

Observed local symbols/macros: template macros and include-time declarations.

## Control Flow
It allocates the multi, derives the domain local space, builds one zero element, copies it into every output dimension, and handles the zero-output case by retaining only the allocated multi/explicit-domain state.

## Dependencies
Direct includes or include-time dependencies visible in this file: isl/space.h, isl/local_space.h, isl_multi_macro.h, isl_multi_zero_space_templ.c.

## Integration Points
These fragments integrate through `isl_multi_macro.h` and are included by concrete ISL type instantiations rather than compiled as standalone translation units. They depend on the core `isl_multi_templ.c` take/restore/COW helpers and on element-type callbacks named through `EL`.

## Risks
The main risks are ownership mistakes with __isl_take/__isl_give values, parameter-space mismatches, and silent template-instantiation regressions because many functions are compiled only through macro expansion for concrete BASE/DOMBASE combinations.

## Test/Build Signals
Build signal comes from compiling Polly's bundled ISL with the concrete template instantiations enabled. Runtime confidence should come from ISL tests that exercise parsing, parameter alignment, domain intersection, arithmetic on multi expressions, and invalid-space error paths.
