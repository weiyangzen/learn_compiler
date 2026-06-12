# Research: sources/llvm-project/polly/lib/External/isl/isl_multi_dim_id_templ.c

## Purpose
Adds generated dimension-name and dimension-id accessors/mutators for multi expression spaces.

## Important APIs/Data Structures
APIs include generated `find_dim_by_name`, `find_dim_by_id`, `get_dim_id`, `set_dim_name`, and `set_dim_id`.

Observed local symbols/macros: FN(MULTI(BASE),get_dim_id).

## Control Flow
Queries delegate to `isl_space`; setters copy/reset the multi space through `reset_space`, which also propagates domain-space changes to elements.

## Dependencies
Direct includes or include-time dependencies visible in this file: isl/space.h, isl_multi_macro.h.

## Integration Points
These fragments integrate through `isl_multi_macro.h` and are included by concrete ISL type instantiations rather than compiled as standalone translation units. They depend on the core `isl_multi_templ.c` take/restore/COW helpers and on element-type callbacks named through `EL`.

## Risks
The main risks are ownership mistakes with __isl_take/__isl_give values, parameter-space mismatches, and silent template-instantiation regressions because many functions are compiled only through macro expansion for concrete BASE/DOMBASE combinations.

## Test/Build Signals
Build signal comes from compiling Polly's bundled ISL with the concrete template instantiations enabled. Runtime confidence should come from ISL tests that exercise parsing, parameter alignment, domain intersection, arithmetic on multi expressions, and invalid-space error paths.
