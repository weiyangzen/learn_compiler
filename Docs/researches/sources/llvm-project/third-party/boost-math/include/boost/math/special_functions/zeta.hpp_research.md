# Research: sources/llvm-project/third-party/boost-math/include/boost/math/special_functions/zeta.hpp

## Purpose
This header implements the public `boost::math::zeta` Riemann zeta function for scalar real-like types. It handles ordinary positive arguments, the pole at `s == 1`, negative arguments via the functional equation, integer closed forms, and precision-dependent approximation paths.

## Important APIs/Data Structures
- Public APIs are `zeta(T s, const Policy&)` and `zeta(T s)`, returning `tools::promote_args<T>::type`.
- `detail::zeta_imp` is the main dispatcher and accepts `s`, `sc = 1 - s`, a normalized policy, and a precision tag.
- `detail::zeta_imp_prec` has specializations for precision tags `0`, `53`, `64`, and `113`; fixed-precision paths use rational polynomial tables and high-precision constants from `BOOST_MATH_BIG_CONSTANT`.
- `detail::zeta_polynomial_series` implements Borwein's algorithm for arbitrary precision fallback.
- `detail::zeta_imp_odd_integer` caches or tables odd positive integer values, using thread-local storage for non-fixed precision types.

## Control Flow
The public wrapper normalizes Boost.Math policies, chooses an evaluation type and precision tag, and calls `zeta_imp`. `zeta_imp` first raises a pole error when `sc == 0`, returns `1` for arguments larger than the active precision, then checks integer arguments for exact or closed-form handling. Negative integers and even positive integers use Bernoulli/factorial formulas where possible, odd positive integers use tables or cache, small `|s|` uses a local expansion near zero, negative non-integers use the zeta functional equation, and remaining positive values go through precision-specific rational approximations or the polynomial series.

## Dependencies
The header depends on Boost.Math policy/error handling, precision utilities, series helpers, big constants, gamma/factorial/Bernoulli support, and `sin_pi`. It also uses standard math functions through Boost's `BOOST_MATH_STD_USING` convention and conditionally suppresses GCC float128 pedantic warnings.

## Integration Points
It is a core special function included through `math_fwd.hpp` declarations and consumed wherever Boost.Math exposes `zeta`. Policy normalization controls promotion and error behavior, so callers integrating this function rely on the same policy semantics as distributions and other special functions.

## Risks
The implementation is highly sensitive to precision tag selection and table constants. The pole at one, negative functional-equation branch, and integer overflow/rounding around `itrunc` are important edge cases. The thread-local odd-integer cache has a platform-specific static assertion for non-trivial thread-local types. Arbitrary precision paths are less covered in comments and depend on series convergence and changing precision detection.

## Test/Build Signals
Useful signals are compile coverage under double, long double, float128, and multiprecision configurations; policy tests for pole/overflow handling; exact known values for negative integers, even positive integers, and odd integer table values; and regression checks near `s == 1`, `s == 0`, and large positive `s`. Build configurations with `BOOST_MATH_USE_FLOAT128`, disabled exceptions, and thread-local restrictions should be included.
