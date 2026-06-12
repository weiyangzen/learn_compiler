# Research: sources/llvm-project/third-party/boost-math/include/boost/math/special_functions/detail/bessel_k1.hpp

## Purpose
This header implements the internal modified Bessel function of the second kind, order one, `K_1(x)`. It provides precision-specialized rational approximations for the singular small-argument region and exponentially decaying large-argument region.

## Important APIs/Data Structures
The primary API is `boost::math::detail::bessel_k1(const T& x)`, which dispatches to `bessel_k1_imp` specializations for precision tags `24`, `53`, `64`, `113`, or fallback `0`. Coefficient arrays `P`, `Q`, and `P2/Q2` are evaluated through `tools::evaluate_rational` or polynomial division, depending on precision branch.

## Control Flow
For `x <= 1`, the implementation forms a correction term plus the leading `1/x` singularity and a `log(x)` contribution. For larger `x`, it evaluates an asymptotic rational correction in `1/x` and multiplies by `exp(-x) / sqrt(x)`. Extended precision branches add additional interval splits such as `x < 4` before the generic large-argument branch.

## Dependencies
Dependencies include Boost config, type traits, numeric limits, precision helpers, rational tools, big constants, policy error handling, and assertions. Standard math functions are imported with `BOOST_MATH_STD_USING`.

## Integration Points
`bessel_kn.hpp` uses `bessel_k1` directly for `n == 1` and as a recurrence seed for higher integer order `K_n`. Higher-level Boost.Math wrappers are responsible for domain policies.

## Risks
The `1/x` singularity and logarithmic term make very small `x` sensitive to overflow and cancellation. Large-argument paths can underflow, and changing the split-exponential form can alter behavior near exponent limits. Unsupported precision falls into assertions.

## Test/Build Signals
Tests should cover small positive `x`, `x == 1`, extended-precision split boundaries, high `x`, and recurrence consistency with `K_0`/`K_n`. Build signals include MSVC warning pragmas and float128 compatibility.
