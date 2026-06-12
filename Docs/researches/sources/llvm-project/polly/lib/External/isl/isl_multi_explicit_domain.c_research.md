# Research: sources/llvm-project/polly/lib/External/isl/isl_multi_explicit_domain.c

## Purpose
Implements explicit-domain support for multi expressions that can carry a domain when their output arity is zero.

## Important APIs/Data Structures
Important helpers include generated `has_explicit_domain`, `check_has_explicit_domain`, `get/set/copy_explicit_domain`, `intersect_explicit_domain`, `align_explicit_domain_params`, `reset_explicit_domain_space`, `free_explicit_domain`, `equal_explicit_domain`, and `check_explicit_domain`.

Observed local symbols/macros: FN, MULTI.

## Control Flow
The control path treats only zero-dimensional multi objects as domain-bearing. Transformations copy or take the domain, branch between parameter-set and concrete-domain handling, then store the result back with COW discipline.

## Dependencies
Direct includes or include-time dependencies visible in this file: isl_multi_macro.h.

## Integration Points
These fragments integrate through `isl_multi_macro.h` and are included by concrete ISL type instantiations rather than compiled as standalone translation units. They depend on the core `isl_multi_templ.c` take/restore/COW helpers and on element-type callbacks named through `EL`.

## Risks
The main risks are ownership mistakes with __isl_take/__isl_give values, parameter-space mismatches, and silent template-instantiation regressions because many functions are compiled only through macro expansion for concrete BASE/DOMBASE combinations.

## Test/Build Signals
Build signal comes from compiling Polly's bundled ISL with the concrete template instantiations enabled. Runtime confidence should come from ISL tests that exercise parsing, parameter alignment, domain intersection, arithmetic on multi expressions, and invalid-space error paths.
