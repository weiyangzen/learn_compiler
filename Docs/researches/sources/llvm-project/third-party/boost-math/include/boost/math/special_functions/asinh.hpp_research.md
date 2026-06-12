# Research: sources/llvm-project/third-party/boost-math/include/boost/math/special_functions/asinh.hpp

## Purpose
This header implements `boost::math::asinh`, the inverse hyperbolic sine, with policy-aware promotion and numerically stable formulas for small, medium, and large arguments.

## Important APIs/Data Structures
- Public APIs: `asinh(T x)` and `asinh(T x, const Policy&)`.
- Detail API: `detail::asinh_imp(T x, const Policy&)`.
- Type plumbing uses `tools::promote_args`, `policies::evaluation`, `policies::normalise`, and `policies::checked_narrowing_cast`.

## Control Flow
`asinh_imp` rejects NaN through policy domain handling. For positive values above `forth_root_epsilon`, it chooses between a large-`x` Laurent approximation, a small positive `log1p(x + sqrt1pm1(x*x))` form, and the standard `log(x + sqrt(x*x + 1))`. Negative values mirror through odd symmetry. Very small values return `x` or `x - x^3/6` depending on `root_epsilon`.

## Dependencies
Direct dependencies are `<cmath>`, precision tools, `math_fwd.hpp`, `sqrt1pm1.hpp`, `log1p.hpp`, constants, and floating-point classification. The implementation only uses APIs visible from these includes and standard math via `BOOST_MATH_STD_USING`.

## Integration Points
The public overloads fit Boost.Math's common special-function pattern: compute in the policy-selected evaluation type, disable automatic float/double promotion in the forwarding policy, then narrow to the promoted result type. `chebyshev.hpp` may use Boost's `acosh` alternative in older configurations, but this file itself is a standalone inverse-hyperbolic function.

## Risks
The branch thresholds are precision-sensitive. Regressions in `sqrt1pm1` or `log1p` would directly affect cancellation avoidance for small positive values. NaN is treated as a domain error even though some standard libraries propagate NaN. Recursive negative handling calls the public `asinh(-x, pol)`, so overload resolution and policy forwarding must remain intact.

## Test/Build Signals
Test signals include values near zero, around `forth_root_epsilon`, around `0.5`, very large finite inputs, negative symmetry, NaN policy behavior, and narrowing behavior for `float` and mixed policy builds. Header-only build checks should include C++ modes used by Boost.Math.
