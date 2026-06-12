# Research: sources/llvm-project/third-party/boost-math/include/boost/math/special_functions/pow.hpp

## Purpose

This header implements `boost::math::pow<N>(base)`, a constexpr-friendly power function where the exponent is a compile-time integer. It avoids runtime `std::pow` for fixed exponents and integrates Boost.Math policy errors for indeterminate and overflow cases.

## Important APIs/Data Structures

- `detail::positive_power<N, M>` recursively computes positive integer powers by exponentiation by squaring, with a specialization for odd exponents and a base specialization for `N == 1`.
- `detail::power_if_positive<N, bool>` selects positive/zero/negative exponent handling.
- `power_if_positive<N, false>` computes reciprocal positive powers and raises overflow when taking a negative power of zero.
- `power_if_positive<0, true>` returns one except for zero, where it raises an indeterminate-result error.
- Public `pow<N>(T base, const Policy& policy)` promotes `T` and dispatches.
- Public `pow<N>(T base)` uses the default policy.

## Control Flow

For positive `N`, recursion computes `pow<N/2>(base)` and squares it, multiplying by `base` in odd cases. For negative `N`, the implementation checks `base == 0`, raises a policy overflow error for zero, otherwise returns `1 / positive_power<-N>::result(base)`. For `N == 0`, it raises a policy indeterminate result for `base == 0`, otherwise returns `1`.

## Dependencies

The header includes Boost.Math config, policies, policy error handling, and promotion. It conditionally includes `math_fwd.hpp` unless `BOOST_MATH_HAS_NVRTC` is defined.

## Integration Points

`math_fwd.hpp` declares `pow<N>` and macro wrappers. The implementation is header-only and suited for compile-time or inline numeric code in Boost.Math and user code that needs exact integer-exponent semantics with Boost policies.

## Risks

Recursive template instantiation depth grows logarithmically in `|N|` but still depends on compiler limits for extreme exponents. Intermediate products can overflow before the final result, and only the explicit zero cases use policy errors; normal arithmetic overflow follows the type's behavior. `0^0` is treated as policy indeterminate rather than returning one, which callers must expect.

## Test/Build Signals

Tests should cover positive, odd, even, negative, and zero exponents; zero bases; negative bases; integer inputs promoted to floating types; and custom policy handling for zero negative powers and `0^0`. Build signals should include constexpr usage and GPU-annotated compilation paths.
