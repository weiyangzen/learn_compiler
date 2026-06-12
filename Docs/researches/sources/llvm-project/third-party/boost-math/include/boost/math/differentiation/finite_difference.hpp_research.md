# Research: sources/llvm-project/third-party/boost-math/include/boost/math/differentiation/finite_difference.hpp

## Purpose
This header provides numerical differentiation helpers based on finite differences and the complex-step method. It documents the conditioning tradeoffs of finite differences and exposes a small header-only API under `boost::math::differentiation`.

## Important APIs/Data Structures
- `complex_step_derivative(const F f, Real x)` evaluates `f(x + i epsilon)` and returns the imaginary part scaled by `1 / epsilon`.
- `finite_difference_derivative<F, Real, order>(f, x, error)` dispatches to supported finite difference orders.
- `detail::fd_tag<N>` selects formulas for orders `1`, `2`, `4`, `6`, and `8`.
- `detail::make_xph_representable(x, h)` adjusts step size so `x + h` is representable.

## Control Flow
The public finite-difference function creates an `fd_tag<order>` and calls the matching overload. Each overload chooses a step size from machine epsilon, evaluates symmetric or one-sided stencil points, and optionally estimates an error term from a higher-order difference formula plus function-evaluation roundoff. Unsupported orders instantiate a dependent `static_assert`.

## Dependencies
The header includes `<complex>` and `boost/math/special_functions/next.hpp`. It uses standard math functions through ADL, `std::numeric_limits`, and Boost `nextafter` handling for representable steps.

## Integration Points
Callers provide callable objects that accept `Real` for finite differences or `std::complex<Real>` for complex-step differentiation. The API is independent of the distribution code but shares Boost.Math numeric conventions.

## Risks
Finite differences are explicitly ill-conditioned as `h` approaches zero and may evaluate user functions many times. Complex-step differentiation requires the target function to preserve complex arithmetic analytically. The representable-step fix can be defeated by compiler options such as fast-math, as noted in the source comments.

## Test/Build Signals
Tests should compare derivatives for smooth functions across all supported orders and validate optional error estimates. Build checks should cover unsupported-order static assertions, complex-step callability, and behavior near large `x` where `x + h == x` would otherwise occur.
