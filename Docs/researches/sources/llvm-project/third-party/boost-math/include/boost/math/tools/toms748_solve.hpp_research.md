# Research: sources/llvm-project/third-party/boost-math/include/boost/math/tools/toms748_solve.hpp

## Purpose
This header implements bracketed root finding using TOMS Algorithm 748, plus tolerance predicates and a helper that first expands a bracket around a guess.

## Important APIs/data structures
- `eps_tolerance<T>` compares bracket endpoints by relative epsilon or requested bit precision.
- `equal_floor`, `equal_ceil`, and `equal_nearest_integer` are tolerance predicates for discrete quantile searches.
- `toms748_solve` overloads solve with known or computed endpoint function values.
- `bracket_and_solve_root` expands an interval from a guess, then calls `toms748_solve`.
- Detail functions include `bracket`, `safe_div`, `secant_interpolate`, `quadratic_interpolate`, and `cubic_interpolate`.

## Control flow
The main solver validates iteration budget, endpoint order, tolerance, exact endpoint zeros, and sign bracketing. It takes an initial secant step, then a quadratic step, then loops through cubic or quadratic interpolation, another interpolation, a double-length secant step, and a bisection safeguard when bracket shrinkage is insufficient. Each candidate point is passed through `detail::bracket`, which evaluates the function and replaces the appropriate endpoint while preserving the sign-changing bracket. `bracket_and_solve_root` evaluates the initial guess, walks upward or downward by a multiplicative factor based on monotonicity, increases the factor if bracketing is slow, then delegates to the solver.

## Dependencies
The header depends on Boost.Math config, precision, numeric limits, tuple aliases, integer typedefs, policy error handling, and sign. Optional root-iteration logging is included when `BOOST_MATH_LOG_ROOT_ITERATIONS` is defined. CUDA warning pragmas wrap defaulted tolerance constructors.

## Integration points
`roots.hpp` includes this header for non-GPU builds. Distribution quantile code commonly uses `bracket_and_solve_root` with discrete equality predicates. Policy parameters control domain/evaluation errors for invalid brackets or failed bracketing.

## Risks
The algorithm requires a valid sign-changing bracket unless using the bracketing helper. Function values that are nearly equal can force fallback paths and slower convergence. `bracket_and_solve_root` assumes monotonic direction through the `rising` flag; a wrong flag can expand away from the root until iteration exhaustion. Tolerance predicates divide by endpoint values in some cases and can be sensitive near zero.

## Test/build signals
Tests should cover known endpoint values, invalid order, no sign change, exact endpoint roots, interpolation fallback, bisection safeguard, max-iteration accounting, rising/falling bracketing, near-zero roots, logging builds, and CUDA compilation of tolerance helpers.
