# Research: sources/llvm-project/third-party/boost-math/include/boost/math/special_functions/prime.hpp

## Purpose
`prime.hpp` provides a header-only lookup API for the first 10,000 prime numbers. It is not a primality-test implementation; it is a compact static table and accessor used by Boost.Math callers that need deterministic indexed prime constants.

## Important APIs/Data Structures
- `boost::math::prime(unsigned n, const Policy& pol)` returns the zero-based `n`th prime as `std::uint32_t`.
- `boost::math::prime(unsigned n)` uses the default Boost.Math policy.
- `boost::math::max_prime` is `9999`, the largest valid index.
- `prime_data_imp<bool>` stores table split points `b1 = 53`, `b2 = 6541`, `b3 = 10000` and three arrays:
  - `a1`: 54 `unsigned char` entries for small primes up to 251.
  - `a2`: 6488 `std::uint16_t` entries for the middle range.
  - `a3`: 3458 `std::uint16_t` entries stored as offsets from `0xFFFFu`.

## Control Flow
`prime(n, pol)` checks the index against the table partitions. Indices `0..53` read directly from `a1`; indices `54..6541` read from `a2`; indices `6542..9999` read from `a3` and add `0xFFFFu`. If `n >= 10000`, the function raises a policy-controlled domain error rather than indexing the table.

## Dependencies
The header depends on `boost/math/policies/error_handling.hpp` for domain errors, `boost/math/special_functions/math_fwd.hpp` for forward declarations and configuration macros, plus standard `<array>` and `<cstdint>`. `BOOST_MATH_HAVE_CONSTEXPR_TABLES` selects between in-class `constexpr` table definitions and out-of-class static definitions.

## Integration Points
The public API lives in `boost::math` and is available by including this single header. Consumers rely on Boost.Math policy behavior for out-of-range handling. Build modes that support constexpr tables can use `BOOST_MATH_CONSTEXPR_TABLE_FUNCTION` for compile-time-friendly lookup.

## Risks
The main risk is table integrity: a single wrong constant silently changes numerical behavior. The partition bounds must stay consistent with array lengths and the offset encoding for `a3`. The API is zero-based, so callers expecting one-based prime ordinals can be off by one. Out-of-range behavior depends on the active policy and may throw, return a fallback, or otherwise follow Boost.Math policy configuration.

## Test/Build Signals
Useful signals include compiling with and without `BOOST_MATH_HAVE_CONSTEXPR_TABLES`, checking `prime(0) == 2`, `prime(53) == 251`, boundary reads around `54`, `6541`, `6542`, and `9999`, and confirming `prime(10000)` follows the selected policy's domain-error behavior. Header-only ODR/link tests matter because the table definitions change shape under the constexpr-table macro.
