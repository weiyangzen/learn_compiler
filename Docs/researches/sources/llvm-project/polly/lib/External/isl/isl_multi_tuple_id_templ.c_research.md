# Research: sources/llvm-project/polly/lib/External/isl/isl_multi_tuple_id_templ.c

## Purpose
Adds tuple-name and tuple-id accessors/mutators for generated multi expression spaces.

## Important APIs/Data Structures
APIs include generated `get_tuple_name`, `has_tuple_id`, `has_range_tuple_id`, `get_tuple_id`, `get_range_tuple_id`, `set_tuple_name`, `set_tuple_id`, `set_range_tuple_id`, `reset_tuple_id`, and `reset_range_tuple_id`.

Observed local symbols/macros: FN(MULTI(BASE),get_tuple_id), FN(MULTI(BASE),get_range_tuple_id).

## Control Flow
Queries delegate to `isl_space`; setters COW the multi where needed, edit a copied space, and reset the multi space so element domains remain coherent.

## Dependencies
Direct includes or include-time dependencies visible in this file: isl/space.h, isl_multi_macro.h.

## Integration Points
These fragments integrate through `isl_multi_macro.h` and are included by concrete ISL type instantiations rather than compiled as standalone translation units. They depend on the core `isl_multi_templ.c` take/restore/COW helpers and on element-type callbacks named through `EL`.

## Risks
The main risks are ownership mistakes with __isl_take/__isl_give values, parameter-space mismatches, and silent template-instantiation regressions because many functions are compiled only through macro expansion for concrete BASE/DOMBASE combinations.

## Test/Build Signals
Build signal comes from compiling Polly's bundled ISL with the concrete template instantiations enabled. Runtime confidence should come from ISL tests that exercise parsing, parameter alignment, domain intersection, arithmetic on multi expressions, and invalid-space error paths.
