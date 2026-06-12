# Research: sources/llvm-project/polly/lib/External/isl/isl_multi_from_base_templ.c

## Purpose
Constructs a one-output multi expression from a single base expression.

## Important APIs/Data Structures
Exports generated `from_BASE`; uses element space extraction, range construction, allocation, and generated set-at operation.

Observed local symbols/macros: template macros and include-time declarations.

## Control Flow
It builds the target multi space from the element domain/range, allocates a multi, and stores the single consumed element at output position zero.

## Dependencies
Direct includes or include-time dependencies visible in this file: isl/space.h, isl_multi_macro.h.

## Integration Points
These fragments integrate through `isl_multi_macro.h` and are included by concrete ISL type instantiations rather than compiled as standalone translation units. They depend on the core `isl_multi_templ.c` take/restore/COW helpers and on element-type callbacks named through `EL`.

## Risks
The main risks are ownership mistakes with __isl_take/__isl_give values, parameter-space mismatches, and silent template-instantiation regressions because many functions are compiled only through macro expansion for concrete BASE/DOMBASE combinations.

## Test/Build Signals
Build signal comes from compiling Polly's bundled ISL with the concrete template instantiations enabled. Runtime confidence should come from ISL tests that exercise parsing, parameter alignment, domain intersection, arithmetic on multi expressions, and invalid-space error paths.
