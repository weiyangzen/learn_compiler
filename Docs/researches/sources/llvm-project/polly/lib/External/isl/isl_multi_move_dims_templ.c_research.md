# Research: sources/llvm-project/polly/lib/External/isl/isl_multi_move_dims_templ.c

## Purpose
Moves input/parameter dimensions through a generated multi expression and its explicit domain when applicable.

## Important APIs/Data Structures
Exports generated `move_dims`; uses `isl_space_move_dims`, `EL.move_dims`, and explicit-domain move helpers.

Observed local symbols/macros: template macros and include-time declarations.

## Control Flow
It validates ranges, updates the multi space, applies element-level movement for every output, and mirrors the change into any explicit domain.

## Dependencies
Direct includes or include-time dependencies visible in this file: isl/space.h, isl_multi_macro.h.

## Integration Points
These fragments integrate through `isl_multi_macro.h` and are included by concrete ISL type instantiations rather than compiled as standalone translation units. They depend on the core `isl_multi_templ.c` take/restore/COW helpers and on element-type callbacks named through `EL`.

## Risks
The main risks are ownership mistakes with __isl_take/__isl_give values, parameter-space mismatches, and silent template-instantiation regressions because many functions are compiled only through macro expansion for concrete BASE/DOMBASE combinations.

## Test/Build Signals
Build signal comes from compiling Polly's bundled ISL with the concrete template instantiations enabled. Runtime confidence should come from ISL tests that exercise parsing, parameter alignment, domain intersection, arithmetic on multi expressions, and invalid-space error paths.
