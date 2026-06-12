# Research: sources/llvm-project/polly/lib/External/isl/isl_int_sioimath.h

## Purpose
`isl_int_sioimath.h` implements isl's small-integer-optimized IMath backend. It stores most values directly inside an `isl_sioimath` word and promotes to IMath `mp_int` only when values exceed the small range.

## Important APIs/Data Structures
- `isl_sioimath` is either a tagged small `int32_t` value or an aligned `mp_int` pointer. The least significant bit distinguishes small values.
- `ISL_SIOIMATH_SMALL_MIN` and `ISL_SIOIMATH_SMALL_MAX` define the small range; `INT32_MIN` is deliberately excluded.
- `isl_sioimath_ptr` and `isl_sioimath_src` distinguish mutable destination pointers from read-only value arguments.
- `isl_sioimath_scratchspace_t` provides stack storage for temporary IMath-compatible values.
- The bottom of the header maps the full `isl_int_*` API onto `isl_sioimath_*` operations.

## Control Flow
- Inline helpers decode/encode small and big representations, create temporary big views for small/native arguments, promote values to heap-backed IMath objects, and demote results when possible.
- Arithmetic functions generally attempt small fast paths with overflow checks; on overflow or big inputs they route through IMath operations and then demote.
- Comparison, sign, fits/getters, hashing, and divisibility similarly branch on representation and avoid heap work when operands are small.
- Declarations for a few non-inline routines are completed by `isl_int_sioimath.c`.

## Dependencies
- Requires fixed-width integer headers, `limits.h`, `stdlib.h`, `isl_imath.h`, and `isl/hash.h`.
- Assumes pointer alignment leaves the low bit clear for big pointers and that `long` can represent `int32_t`.

## Integration Points
- Selected through `isl_int.h` when `USE_IMATH_FOR_MP` and `USE_SMALL_INT_OPT` are enabled.
- Used transparently by matrix, affine, parser, scheduler, and LP code that operates through `isl_int_*` macros.

## Risks
- Tagged-pointer representation is sensitive to platform assumptions about alignment, pointer width, and signed shifts.
- Alias-sensitive operations must handle destinations that overlap operands and must not leak promoted big values.
- Overflow detection and the `INT32_MIN` exclusion are central correctness points; mistakes can silently corrupt constraints.
- Much of the backend is inline macro-heavy code, so compile diagnostics can be hard to interpret.

## Test/Build Signals
- Build coverage should include 32-bit and 64-bit targets where possible, plus compilers with different `long` and pointer sizes.
- Tests should stress transitions between small and big values, all division rounding modes, add/sub/mul overflow boundaries, hashing, string conversion, and mixed small/big comparisons.
