# Research: sources/llvm-project/third-party/boost-math/include/boost/math/tools/roots.hpp

## Purpose
This header provides root-finding utilities: bisection, Newton-Raphson, Halley, Schroder/Schroeder iteration, complex Newton with Muller fallback, and stable quadratic roots. It is the higher-level root-solving interface layered over policy error handling and, outside GPU builds, TOMS748 support.

## Important APIs/data structures
- `bisect` returns a bracketing `boost::math::pair<T,T>` for a sign-changing interval.
- `newton_raphson_iterate` expects a functor returning function and first derivative.
- `halley_iterate` and `schroder_iterate` expect function, first derivative, and second derivative.
- `schroeder_iterate` is a backward-compatible spelling of Schroder iteration.
- `complex_newton` solves complex roots from a functor returning value and derivative.
- `quadratic_roots` promotes arguments, then computes real, complex, or multiprecision quadratic roots.
- Detail helpers unpack tuple-like functor results and handle zero-derivative or out-of-bounds steps.

## Control flow
Bisection validates argument order and sign change, then halves the interval until tolerance or iteration exhaustion. Newton evaluates `(f, f')`, computes `delta = f/f'`, dampens non-convergent or out-of-range steps, updates brackets from the previous guess, and raises an evaluation error if both bracket endpoints indicate no root. Halley and Schroder share `detail::second_order_root_finder`, which computes a second-order step, falls back to Newton on unstable derivative information, brackets roots by walking toward interval endpoints when needed, and clamps to adjacent representable values after severe out-of-bounds moves. `complex_newton` normally applies Newton correction but switches to Muller's method when the derivative is zero; it terminates when three consecutive iterates cluster or returns NaN if residual quality is insufficient. `quadratic_roots` handles degenerate linear cases, zero middle coefficient, negative discriminants for real types, FMA-based discriminants for built-in floating types, and a naive discriminant for complex/multiprecision paths.

## Dependencies
The header depends on Boost.Math config, complex type detection, type traits, integer typedefs, numeric limits, tuple aliases, sign, policies, and error handling. Non-GPU builds include `next.hpp` and `toms748_solve.hpp`. C++17 `if constexpr` controls the quadratic root implementation.

## Integration points
Distribution quantiles and special functions use these routines to invert monotone functions or refine approximations. Functor return values can be tuple-like or `boost::math::pair`, using ADL `get` support. Policy error handling determines whether invalid ranges or no-root conditions throw, return sentinels, or follow configured behavior.

## Risks
Derivative-based methods require good initial bounds and derivative values; bad functors can cause false no-root errors or slow convergence. Several safeguards depend on sign changes, so even-multiplicity roots are difficult. Complex Newton has heuristic termination and a non-scale-invariant final residual check. Quadratic complex degeneracy checks contain narrow branch conditions and no FMA path for complex or multiprecision values. GPU/NVRTC paths exclude portions of the recursive second-order code.

## Test/build signals
Tests should cover exact endpoint roots, invalid brackets, zero derivative fallback, out-of-range Newton/Halley steps, max-iteration accounting, complex roots with derivative zeros, and quadratic degenerate cases. Build signals include GPU/NVRTC conditional compilation and C++17 availability for `quadratic_roots`.
