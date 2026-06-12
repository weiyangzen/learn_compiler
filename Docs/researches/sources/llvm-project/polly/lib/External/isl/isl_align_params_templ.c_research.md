# Research: sources/llvm-project/polly/lib/External/isl/isl_align_params_templ.c

## Purpose

This template generates a helper that aligns parameters of two isl objects before a binary operation. If parameter spaces already match, it returns success without modifying the objects. Otherwise, it validates named parameters and realigns each object to the other's space.

## Important APIs/Data Structures

- Generated function shape: `isl_stat ARG1_align_params_SUFFIX(ARG1 **obj1, ARG2 **obj2)`.
- Uses generated type operations: `ARG*_peek_space`, `ARG*_check_named_params`, `ARG*_align_params`, `ARG*_get_space`, and `ARG*_free`.
- Uses `isl_space_has_equal_params` to test whether parameter dimensions already match.
- Returns `isl_stat_ok` or `isl_stat_error`.

## Control Flow

The generated function peeks at both spaces and calls `isl_space_has_equal_params`. If the parameters are equal, it returns success. If not, it checks that both objects have named parameters; unnamed parameter mismatch is treated as an error. It then consumes and replaces each object pointer by calling `align_params` against the other object's space. If either replacement fails, both object pointers are freed and set to the free result through the error path.

## Dependencies

- Template macros `ARG1`, `ARG2`, and `SUFFIX` must be defined by the including file.
- Type-specific functions generated or implemented elsewhere for each argument type.
- `isl_space` parameter comparison and object ownership conventions.

## Integration Points

The generated function is used before binary operations over affine, set, map, or union-like objects where parameters must be aligned by name. It centralizes the "fast path if already equal, otherwise named alignment" pattern and standardizes failure cleanup for both operands.

## Risks

- The function takes borrowed pointers to owned objects and may replace or free `*obj1` and `*obj2`; callers must pass mutable ownership containers and respect the updated values.
- Alignment uses `ARG2_get_space(*obj2)` before aligning the second object against `ARG1_get_space(*obj1)`, so failure after the first alignment leaves cleanup to the shared error path.
- Objects with unnamed mismatched parameters are rejected; callers that expect positional parameter matching need a different path.

## Test/Build Signals

- Build tests should compile every instantiation with the expected generated function names.
- Behavioral tests should cover already-equal parameters, reorderable named parameters, missing names, and failures in one of the type-specific alignment functions.
- Memory/error-path tests should ensure both objects are freed on failure and not leaked after partial alignment.
