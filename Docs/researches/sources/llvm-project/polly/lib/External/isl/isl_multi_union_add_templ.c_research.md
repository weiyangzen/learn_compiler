# Research: sources/llvm-project/polly/lib/External/isl/isl_multi_union_add_templ.c

## Purpose
Implements union-add semantics for generated multi expressions whose elements support union addition.

## Important APIs/Data Structures
Exports generated `union_add`; uses `bin_op`, explicit-domain checks, non-trivial-domain tests, `DOM.is_params`, and `DOM.union`.

Observed local symbols/macros: template macros and include-time declarations.

## Control Flow
For non-empty multis it delegates elementwise union addition. For zero-output explicit-domain multis it aligns spaces, handles unconstrained domains as identity cases, rejects mixing parameter and concrete domains, and unions compatible explicit domains.

## Dependencies
Direct includes or include-time dependencies visible in this file: isl_multi_macro.h.

## Integration Points
These fragments integrate through `isl_multi_macro.h` and are included by concrete ISL type instantiations rather than compiled as standalone translation units. They depend on the core `isl_multi_templ.c` take/restore/COW helpers and on element-type callbacks named through `EL`.

## Risks
The main risks are ownership mistakes with __isl_take/__isl_give values, parameter-space mismatches, and silent template-instantiation regressions because many functions are compiled only through macro expansion for concrete BASE/DOMBASE combinations.

## Test/Build Signals
Build signal comes from compiling Polly's bundled ISL with the concrete template instantiations enabled. Runtime confidence should come from ISL tests that exercise parsing, parameter alignment, domain intersection, arithmetic on multi expressions, and invalid-space error paths.
