# Research: sources/llvm-project/polly/lib/External/isl/isl_multi_arith_templ.c

## Purpose
Implements generated arithmetic for multi expressions: add, subtract, scale, divide, modulo, and negation.

## Important APIs/Data Structures
APIs include generated `add`, `sub`, `scale_val`, `scale_down_val`, `scale_multi_val`, `scale_down_multi_val`, `mod_multi_val`, and `neg`.

Observed local symbols/macros: MULTI.

## Control Flow
Binary add/sub delegate to `bin_op`; scalar scaling validates rational values and rejects division by zero; multi-value operations use `fn_multi_val`; negation uses the unary-operation control structure.

## Dependencies
Direct includes or include-time dependencies visible in this file: isl/space.h, isl_val_private.h, isl_multi_macro.h.

## Integration Points
These fragments integrate through `isl_multi_macro.h` and are included by concrete ISL type instantiations rather than compiled as standalone translation units. They depend on the core `isl_multi_templ.c` take/restore/COW helpers and on element-type callbacks named through `EL`.

## Risks
The main risks are ownership mistakes with __isl_take/__isl_give values, parameter-space mismatches, and silent template-instantiation regressions because many functions are compiled only through macro expansion for concrete BASE/DOMBASE combinations.

## Test/Build Signals
Build signal comes from compiling Polly's bundled ISL with the concrete template instantiations enabled. Runtime confidence should come from ISL tests that exercise parsing, parameter alignment, domain intersection, arithmetic on multi expressions, and invalid-space error paths.
