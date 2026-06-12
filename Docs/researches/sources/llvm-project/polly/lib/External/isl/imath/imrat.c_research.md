# Research: sources/llvm-project/polly/lib/External/isl/imath/imrat.c

## Purpose
`imrat.c` implements arbitrary-precision rational arithmetic on top of imath integers. It manages normalized numerator/denominator pairs, arithmetic, comparisons, integer interop, string conversion, decimal conversion with rounding, and parsing.

## Important APIs and Data Structures
The public object is `mpq_t`/`mp_rat`, containing `mpz_t num` and `mpz_t den`. Public APIs include `mp_rat_init*`, `mp_rat_set_*`, `mp_rat_reduce`, `mp_rat_copy`, `mp_rat_add/sub/mul/div`, integer variants, `mp_rat_expt`, comparisons, integer conversion, string/decimal output, and string/decimal input. Internal helpers include `s_rat_reduce` and `s_rat_combine`.

## Control Flow
Initialization creates a zero numerator and denominator one. Mutating setters and arithmetic reduce through `s_rat_reduce`, which divides numerator and denominator by their GCD, canonicalizes zero to `0/1`, and keeps the sign on the numerator. Addition and subtraction either combine common denominators directly or cross-multiply temporary numerators. Decimal output divides numerator by denominator, scales the remainder for precision, applies the requested rounding mode, then writes integer and fractional pieces. Decimal input parses integer and fractional parts, builds a denominator as a power of the radix, adds the fraction, and reduces.

## Dependencies
The file includes `imrat.h` and uses assert, ctype, stdlib, and string. All arithmetic depends on `imath.c` integer primitives.

## Integration Points
`gmp_compat.c` wraps these APIs for `impq_*` behavior. `imdrover.c` uses them for rational `.tc` tests. The public contract is declared in `imrat.h`.

## Risks
Rational correctness depends on all callers preserving canonical denominator invariants or calling `mp_rat_reduce`. Division and reciprocal return `MP_UNDEF` for zero divisors. The source text contains apparent duplicated or malformed lines in places, so build verification matters. Decimal rounding and buffer-limit handling are subtle and have a higher risk of off-by-one behavior.

## Test and Build Signals
Rational behavior is tested through `imdrover.c` handlers such as `qadd`, `qdiv`, `qtostr`, `qtodec`, and `qrdec`, plus GMP compatibility tests for supported `mpq_*` functions. Build requires `imath.c` and `imrat.h`.
