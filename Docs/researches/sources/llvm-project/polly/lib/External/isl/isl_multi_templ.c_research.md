# Research: sources/llvm-project/polly/lib/External/isl/isl_multi_templ.c

## Purpose
Provides the core implementation template for all generated `isl_multi_*` container types.

## Important APIs/Data Structures
Important APIs cover context/space access, allocation, duplication, COW, copy/free, element get/take/restore/set, list conversion, space/domain reset, parameter alignment, construction from lists, dimension dropping, range products/factors/splice, binary operations, predicates, and plain equality.

Observed local symbols/macros: MULTI_NAME, FN(MULTI(BASE),peek_space), FN(MULTI(BASE),get_space), FN(MULTI(BASE),get_domain_space), FN(MULTI(BASE),take_space), TYPE, FN, FN(MULTI(BASE),get_at), FN(FN(MULTI(BASE),get),BASE), MULTI.

## Control Flow
Control flow centers on reference-counted containers with flexible output element storage. Mutating operations take or copy the space/element, transform it, and restore it. Parameter alignment computes reorderings and realigns element domains. Product/splice/factor operations update spaces and element arrays together, while `bin_op`, `any`, and `every` provide reusable loops for smaller templates.

## Dependencies
Direct includes or include-time dependencies visible in this file: isl/id.h, isl_space_private.h, isl/set.h, isl_reordering.h, isl_multi_macro.h, check_type_range_templ.c, isl_check_named_params_templ.c, isl_align_params_bin_templ.c, isl_type_has_equal_space_bin_templ.c, isl_type_check_equal_space_templ.c, isl_from_range_templ.c.

## Integration Points
These fragments integrate through `isl_multi_macro.h` and are included by concrete ISL type instantiations rather than compiled as standalone translation units. They depend on the core `isl_multi_templ.c` take/restore/COW helpers and on element-type callbacks named through `EL`.

## Risks
The main risks are ownership mistakes with __isl_take/__isl_give values, parameter-space mismatches, and silent template-instantiation regressions because many functions are compiled only through macro expansion for concrete BASE/DOMBASE combinations.

## Test/Build Signals
Build signal comes from compiling Polly's bundled ISL with the concrete template instantiations enabled. Runtime confidence should come from ISL tests that exercise parsing, parameter alignment, domain intersection, arithmetic on multi expressions, and invalid-space error paths.
