# Research: sources/llvm-project/polly/lib/External/isl/include/isl/polynomial_type.h

## Purpose
`polynomial_type.h` provides forward declarations and list type declarations for ISL polynomial objects.

## Important APIs/Data Structures
It declares `isl_qpolynomial`, `isl_term`, exported `isl_pw_qpolynomial`, `isl_qpolynomial_fold`, `isl_pw_qpolynomial_fold`, exported `isl_union_pw_qpolynomial`, and `isl_union_pw_qpolynomial_fold`. It also declares list types for qpolynomials, piecewise qpolynomials, and piecewise qpolynomial folds. `enum isl_fold` defines error, min, max, and list fold modes.

## Control Flow
There is no runtime flow. The header exists as a lightweight type layer for other APIs.

## Dependencies
It includes `isl/ctx.h` and `isl/list.h`.

## Integration Points
`polynomial.h`, `obj.h`, and stream/printer-related headers depend on these type declarations without necessarily needing all polynomial operations.

## Risks
Export annotations and enum values are part of the ABI. Changing fold enum ordering or type names would break consumers and bindings.

## Test/Build Signals
Compile tests should include this header alone and with `polynomial.h`. Binding-generation tests should confirm exported polynomial types and list declarations.
