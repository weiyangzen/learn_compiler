# Research: sources/llvm-project/third-party/boost-math/include/boost/math/special_functions/sqrt1pm1.hpp

## Purpose
`sqrt1pm1.hpp` computes `sqrt(1 + x) - 1` with improved accuracy for small `x`, where direct subtraction loses precision.

## Important APIs/Data Structures
- `boost::math::sqrt1pm1(val, pol)` returns the promoted result with the supplied policy.
- `boost::math::sqrt1pm1(val)` uses the default policy.
- The implementation has no internal data structure beyond promoted `result_type`.

## Control Flow
The function promotes the input and checks `abs(val) > 0.75`. For larger magnitudes it computes the direct expression `sqrt(1 + val) - 1`. For smaller magnitudes it uses the identity `expm1(log1p(val) / 2)`, delegating stability and domain handling to Boost.Math `log1p` and `expm1`.

## Dependencies
The header depends on Boost.Math config, forward declarations, `log1p.hpp`, and `expm1.hpp`. It uses `BOOST_MATH_STD_USING` for standard math names and is marked `BOOST_MATH_GPU_ENABLED`.

## Integration Points
This helper is exposed as a Boost.Math special function and composes existing stable elementary functions. Policy behavior is inherited from `log1p` and `expm1`, especially for domain issues such as `val < -1`.

## Risks
The branch threshold is a numerical tradeoff; changing it can affect accuracy around the transition. Direct evaluation for large magnitude still depends on `sqrt` behavior and may overflow or produce NaN for invalid domains. The stable branch can raise errors through `log1p` before `sqrt` would be evaluated.

## Test/Build Signals
Tests should cover very small positive and negative values, values around `0.75`, `val = -1`, `val < -1`, large positive values, and GPU-enabled compilation. Accuracy should be compared against high-precision references for cancellation-sensitive inputs.
