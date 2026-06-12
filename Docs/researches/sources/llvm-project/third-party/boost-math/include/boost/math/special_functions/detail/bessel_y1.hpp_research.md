# Research: sources/llvm-project/third-party/boost-math/include/boost/math/special_functions/detail/bessel_y1.hpp

## Purpose
This header implements the internal order-one Bessel function of the second kind, `Y_1(x)`. It combines rational approximations, logarithmic corrections involving `J_1(x)`, and large-argument Hankel asymptotics.

## Important APIs/Data Structures
The primary API is `boost::math::detail::bessel_y1(T x, const Policy&)`. It stores coefficient arrays for finite-interval rational approximations and large-argument correction functions, plus root constants for the first two approximation intervals.

## Control Flow
The function asserts positive `x`. For `x <= 4` and `4 < x <= 8`, it evaluates a rational approximation and adds a logarithmic correction `2*log(x/root)*J_1(x)/pi`, using `bessel_j1`. For `x > 8`, it applies a Hankel expansion with correction functions in `(8/x)^2` and addition formulas for the phase equivalent to `x - 3*pi/4`.

## Dependencies
It includes Boost config, `bessel_j1.hpp`, constants, rational tools, big constants, policy error handling, and assertions.

## Integration Points
`bessel_yn.hpp` calls this for `n == 1` and as the second seed for recurrence to higher integer orders. Public Neumann functions reach it through integer-order dispatch.

## Risks
The singular behavior near zero is severe and relies on caller-side domain handling. The logarithmic correction couples correctness to `bessel_j1`. Sign and phase mistakes in the large-argument branch can be hard to detect except around oscillation extrema.

## Test/Build Signals
Tests should cover small positive `x`, branch boundaries `4` and `8`, first-root neighborhoods, recurrence consistency with `Y_0/Y_n`, and large-argument oscillation. Build checks should include float128 and MSVC pragma paths.
