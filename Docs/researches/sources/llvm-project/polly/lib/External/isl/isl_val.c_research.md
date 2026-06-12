# Research: sources/llvm-project/polly/lib/External/isl/isl_val.c

## Purpose

`isl_val.c` implements isl scalar values: integers, rationals, infinities, and NaN. It provides allocation, reference management, arithmetic, comparisons, normalization, printing, chunk/list/multi-value integration, and small compatibility callbacks for generic multi templates.

## Important APIs and Data Structures

- `struct isl_val` is defined privately as `ref`, `isl_ctx *ctx`, numerator `isl_int n`, and denominator `isl_int d`.
- Constructors include `isl_val_zero()`, `one()`, `negone()`, `nan()`, `infty()`, `neginfty()`, integer constructors from signed/unsigned/native isl ints, and rational construction from isl ints.
- Lifecycle APIs include `isl_val_copy()`, `isl_val_dup()`, `isl_val_cow()`, and `isl_val_free()`.
- Arithmetic includes negation, inverse, abs, floor/ceil/trunc, power-of-two, min/max, add/sub/mul/div, modulo, gcd, and extended gcd.
- Predicates/comparisons include `is_int`, `is_rat`, `is_nan`, infinities, zero/one/sign predicates, `<`, `<=`, `==`, `!=`, absolute equality, and comparisons to signed integers.
- The file instantiates list and multi-value templates for `isl_val`.

## Control Flow

Constructors allocate a value, initialize the context reference and integer fields, and set numerator/denominator encodings. Normalization ensures rational denominators are positive and divides numerator/denominator by their gcd. Mutating APIs use copy-on-write before changing numerators or denominators.

Arithmetic first handles NaN, infinity, zero, and identity cases, then performs exact `isl_int` arithmetic and normalizes rational results. Division and inversion convert invalid cases such as division by zero to NaN. Comparisons special-case integers and infinities before cross-multiplying rational values. Printing temporarily flips a negative numerator for formatting, prints `infty`, `-infty`, or `NaN` for denominator zero, then restores the sign.

## Dependencies

The file depends on `isl_int.h`, `isl_ctx_private.h`, and `isl_val_private.h`. It uses isl's arbitrary-precision integer abstraction and includes many generic templates: list templates, multi-value templates, arithmetic templates, dimension/id templates, min/max, product, splice, tuple-id, zero, NaN, and no-domain support.

## Integration Points

`isl_val` is the scalar building block for affine coefficients, vectors, multi-values, and piecewise expressions. The private callbacks such as `isl_val_scale_val()`, `isl_val_scale_down_val()`, `isl_val_mod_val()`, `isl_val_plain_is_equal()`, and no-op dimension functions allow generic `isl_multi_*` templates to instantiate for scalar values.

## Risks

Special values are encoded as denominator zero, so arithmetic must preserve NaN/infinity semantics exactly. Normalization is required before values reach public callers; missing it can break equality and hashing. Ownership is dense in binary arithmetic because both operands are consumed. `isl_printer_print_val()` mutates the numerator temporarily while printing a negative value, so any future error path must still restore it.

## Test and Build Signals

Tests should cover rational normalization, denominator sign normalization, all special-value arithmetic combinations, division by zero, infinity times zero, gcd/gcdext, comparisons across ints/rationals/infinities/NaN, printing, copy-on-write sharing, and generated `isl_multi_val` operations. Build signals include successful compilation against the selected `isl_int` backend and all included templates.
