# Research: sources/llvm-project/third-party/boost-math/include_private/boost/math/tools/remez.hpp

## Purpose
This private header implements a Remez minimax approximation helper for building polynomial or rational approximations to numerical functions over a range.

## Important APIs/data structures
`boost::math::tools::remez_minimax<T>` is the main class. It stores the target `function_type`, `control_points`, linear-system `solution`, error `zeros`, error `maxima`, numerator and denominator orders, range endpoints, relative-error and pinned-origin flags, precision, brake/skew controls, and convergence history. Public APIs include constructors, `reset`, `set_brake`, `iterate`, `numerator`, `denominator`, `chebyshev_points`, `zero_points`, `error_term`, `max_error`, `max_change`, `rotate`, and `rescale`.

## Control flow
Initialization chooses Chebyshev-derived points, optionally skews them, solves an interpolation system, and finds initial error extrema. Each `iterate` call builds a linear system for alternating error at the control points, repeatedly solves it for rational-denominator convergence, sanity-checks the solution and sign alternation, locates zero crossings with `toms748_solve`, finds maxima with `brent_find_minima`, swaps extrema into the next control points, applies optional braking, and returns maximum relative point movement.

## Dependencies
It includes the local `solve.hpp`, Boost minimization/root-finding/polynomial utilities, `boost::function1`, `boost::scoped_array`, Boost.Math constants, and policies/digit utilities.

## Integration points
This is a developer numerical-tooling component used to derive approximations for Boost.Math implementations. It integrates tightly with `boost::math::tools::polynomial<T>`, uBLAS vectors/matrices through `solve`, and Boost.Math root/minima solvers.

## Risks
The algorithm is numerically sensitive. Near-singular systems, poor starting points, denominator convergence failures, zero target values under relative error, and non-alternating error signs can produce warnings or unusable approximations. The pinned mode perturbs origin control points, which can affect functions with roots near zero.

## Test/build signals
Build requires the private Boost.Math tooling stack and uBLAS. Runtime signals include decreasing `max_change`, stable `max_error`, sane numerator/denominator output, and absence of `"Sanity check failed"` or `"Basic sanity check failed"` diagnostics.
