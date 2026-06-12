# Research: sources/llvm-project/polly/lib/External/isl/isl_imath.c

## Purpose

`isl_imath.c` provides imath-backed integer helper functions for hashing, fit checks, multiply-add/subtract by unsigned long, and unsigned-long ceil/floor division wrappers.

## Important APIs and Data Structures

- `isl_imath_hash(mp_int v, uint32_t hash)` hashes an imath integer.
- `isl_imath_fits_slong_p()` and `isl_imath_fits_ulong_p()` test conversion to C long types.
- `isl_imath_addmul_ui()` and `isl_imath_submul_ui()` implement `rop += op1 * op2` and `rop -= op1 * op2`.
- `isl_imath_cdiv_q_ui()` and `isl_imath_fdiv_q_ui()` divide by an unsigned long with ceil/floor rounding.
- Uses imath `mp_int`, `mp_result`, and GMP-compatibility helpers such as `impz_cdiv_q()`.

## Control Flow

Hashing checks the sign, mixes a sign byte for negative values, then hashes used digit bytes. Fit checks attempt imath conversions and return whether they succeed. The arithmetic helpers create a temporary `mp_int` from the unsigned long operand, perform multiplication or division through imath/GMP-compat calls, update the result, and clear the temporary.

## Dependencies

The file includes `isl_int.h`, which selects imath types and compatibility declarations. It depends on imath conversion, initialization, multiplication, addition, subtraction, and division helpers.

## Integration Points

These functions back isl's integer abstraction when compiled with imath instead of GMP. Higher-level coefficient, value, hash, and arithmetic code calls them through `isl_int` macros.

## Risks

Temporary `mp_int` initialization/clear must remain balanced. Hashing raw digit bytes is representation-dependent and should only be used for in-process hash tables. Division helpers must preserve isl/GMP rounding semantics for negative operands even though the divisor is unsigned.

## Test and Build Signals

Build signals require imath-backed `isl_int` compilation. Tests should cover positive, negative, and zero hashes; signed/unsigned long fit boundaries; addmul/submul aliasing with `rop`; and ceil/floor division for positive and negative dividends.
