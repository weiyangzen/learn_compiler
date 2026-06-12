# Research: sources/llvm-project/third-party/boost-math/include/boost/math/tools/simple_continued_fraction.hpp

## Purpose
This header converts finite real values into canonical simple continued fractions and exposes basic statistics over the partial denominators.

## Important APIs/data structures
- `simple_continued_fraction<Real, Z>` stores the original real `x_` and `std::vector<Z> b_` partial denominators.
- Constructor `simple_continued_fraction(Real x)` performs the conversion.
- `partial_denominators()` returns the stored vector.
- `khinchin_geometric_mean()` and `khinchin_harmonic_mean()` summarize denominators after the integer part.
- `operator<<` prints `[a0; a1, ...]` with precision derived from `Real`.

## Control flow
The constructor rejects non-finite inputs, records the floor as the integer part, then repeatedly inverts the fractional remainder and appends floors. It estimates convergence through a modified Lentz-style recurrence until the reconstructed value is within an epsilon-scaled bound of the original value. After the loop it canonicalizes a trailing `1` by folding it into the previous denominator, then verifies that all post-integer denominators are positive to detect integer overflow. Mean functions skip single-term fractions and otherwise accumulate logs or reciprocal denominators.

## Dependencies
It depends on standard containers, streams, math utilities, limits, exceptions, string streams, Boost standalone detection, optional Boost config, and optional `boost::core::demangle` for clearer overflow diagnostics.

## Integration points
The class is a standalone tool in `boost::math::tools` for diagnostics, number theory utilities, and tests. It does not depend on broader Boost.Math numerical policies.

## Risks
The conversion loop depends on floating convergence heuristics and may produce very long expansions for difficult values. Partial denominator storage can overflow the chosen integer type `Z`, which is detected only after casting and positivity checks. Non-finite inputs throw. The stream operator takes a non-const `simple_continued_fraction&`, limiting use with const objects.

## Test/build signals
Tests should include integers, rationals with trailing-one canonicalization, irrational approximations, negative values, non-finite rejection, narrow integer overflow diagnostics, standalone and non-standalone builds, and output formatting precision.
