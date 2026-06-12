# Research: sources/llvm-project/polly/lib/External/isl/isl_int.h

## Purpose
`isl_int.h` is the public-ish internal abstraction header for isl's arbitrary-precision integer type. It selects a backend-specific implementation and exposes backend-independent predicates and printing support to the rest of isl.

## Important APIs/Data Structures
- `isl_int` is defined by one of the included backend headers: GMP, IMath, or small-integer-optimized IMath.
- Backend selection is controlled by `USE_GMP_FOR_MP`, `USE_IMATH_FOR_MP`, and `USE_SMALL_INT_OPT` from `isl_config.h`.
- Common predicates include `isl_int_is_zero`, `isl_int_is_one`, `isl_int_is_negone`, `isl_int_is_pos`, `isl_int_is_neg`, `isl_int_is_nonpos`, and `isl_int_is_nonneg`.
- Declares `isl_printer_print_isl_int`.

## Control Flow
- Preprocessor selection includes the correct backend header before defining shared helper macros.
- If the small integer optimization is not used, `isl_int_print` is implemented generically by converting to a decimal string, printing it with width, and freeing the string through the backend free macro.

## Dependencies
- Depends on `isl/hash.h`, `isl/printer.h`, `string.h`, and `isl_config.h`.
- Delegates all arithmetic, comparison, allocation, hashing, and conversion operations to the selected backend header.

## Integration Points
- Included across isl code that manipulates constraints, vectors, matrices, affine expressions, and parser numeric tokens.
- Provides a stable macro vocabulary so algorithmic code does not directly depend on GMP or IMath names.

## Risks
- Macro-based abstraction gives no type safety across backends; mismatched backend definitions can compile into subtle ABI or ownership errors.
- `isl_int_print` behavior differs when `USE_SMALL_INT_OPT` supplies its own implementation.
- All callers rely on backend-specific `isl_int_free_str` correctness for memory returned by `isl_int_get_str`.

## Test/Build Signals
- Build matrix should cover GMP, plain IMath, and small-integer IMath configurations when supported.
- Numeric tests should cover arithmetic, comparisons, hashing, string conversion, and printing under each backend.
