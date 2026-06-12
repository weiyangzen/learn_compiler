# Research: sources/llvm-project/third-party/boost-math/include/boost/math/special_functions/hankel.hpp

## Purpose
This header implements cylindrical and spherical Hankel functions of the first and second kind as complex-valued wrappers around Boost.Math Bessel functions.

## Important APIs/Data Structures
- Public APIs: `cyl_hankel_1`, `cyl_hankel_2`, `sph_hankel_1`, and `sph_hankel_2`, each with default-policy and explicit-policy overloads.
- Internal dispatch: `detail::hankel_imp` overloads for `bessel_no_int_tag`, `bessel_int_tag`, and `bessel_maybe_int_tag`.
- `detail::sph_hankel_imp` maps spherical Hankel functions to cylindrical order `v + 1/2`.

## Control Flow
The cylindrical implementation chooses integer or non-integer Bessel paths through `bessel_traits` and `iconv`. Positive `x` uses `J_v(x) + sign * i Y_v(x)`, with integer small-order optimization using `bessel_jn` and `bessel_yn`. Negative `x` is analytically continued into the complex plane, with separate formulas for integer and non-integer order. `x == 0` raises overflow through the policy because `Y` or both components diverge. Spherical wrappers multiply the cylindrical result by `sqrt(pi / 2) / sqrt(x)`.

## Dependencies
The file depends on Boost config, Boost complex support, math forward declarations, `bessel.hpp`, integer conversion helper `detail/iconv.hpp`, constants, and policy error handling.

## Integration Points
Hankel functions integrate directly with Boost Bessel traits and policy-controlled narrowing. Their result type is `boost::math::complex<result_type>`, so downstream callers can use the same complex abstraction as other Boost.Math code.

## Risks
Analytic continuation for negative `x` depends on complex `pow`, `log`, and branch choices. The integer shortcut is limited to `abs(v) < 200` and `x > 0`; other cases fall back to less specialized paths. Spherical functions divide by `sqrt(x)`, so behavior near zero is dominated by the underlying overflow handling.

## Test/Build Signals
Tests should cover integer and non-integer orders, positive and negative `x`, `x == 0`, first versus second kind sign conventions, spherical wrappers, and policy behavior for overflow. Build checks should include complex and GPU-enabled configurations if supported.
