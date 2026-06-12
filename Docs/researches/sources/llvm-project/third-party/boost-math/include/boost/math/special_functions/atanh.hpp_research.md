# Research: sources/llvm-project/third-party/boost-math/include/boost/math/special_functions/atanh.hpp

## Purpose
This header implements `boost::math::atanh`, the inverse hyperbolic tangent, including endpoint/domain handling and cancellation-resistant formulas inside `(-1, 1)`.

## Important APIs/Data Structures
- Public APIs: `atanh(T x, const Policy&)` and `atanh(T x)`.
- Detail API: `detail::atanh_imp(T x, const Policy&)`.
- Uses Boost policy types for promotion, evaluation precision, domain errors, overflow errors, and checked narrowing.

## Control Flow
`atanh_imp` first validates `x >= -1`, `x <= 1`, and non-NaN input. Values within one epsilon of `-1` or `1` raise signed overflow. For non-small magnitudes it uses either the stable half-difference of `log1p` calls when `|x| < 0.5`, or the standard `log((1+x)/(1-x))/2` formula. Very small values return `x` or `x + x^3/3`.

## Dependencies
Direct dependencies include Boost config, precision tools, policy error handling, `math_fwd.hpp`, `log1p.hpp`, and `fpclassify.hpp`. It uses standard `abs` and `log` through `BOOST_MATH_STD_USING`.

## Integration Points
The API follows the same promotion and forwarding-policy model as adjacent Boost.Math elementary special functions. `BOOST_MATH_GPU_ENABLED` marks the implementation and overloads for CUDA/device-compatible builds when dependencies also support them.

## Risks
Endpoint handling is intentionally policy-mediated overflow, not a finite fallback. Threshold changes near `1 - epsilon` can alter observable behavior. The `log((1+x)/(1-x))` branch may overflow or lose precision if used too close to endpoints, so the `log1p` branch boundary is important.

## Test/Build Signals
Tests should cover invalid inputs outside `[-1, 1]`, exact and near endpoints, `0`, small values around `root_epsilon`, positive/negative symmetry, NaN handling, and GPU-annotated compilation. Policy variants should confirm domain and overflow behavior.
