# Research: sources/llvm-project/third-party/boost-math/include/boost/math/interpolators/detail/cardinal_quadratic_b_spline_detail.hpp

## Purpose
Implements quadratic cardinal B-spline coefficient construction and value/derivative evaluation.

## Important APIs/Data Structures
`cardinal_quadratic_b_spline_detail<Real>` stores coefficient vector `m_alpha`, origin, spacing, and boundary data. It exposes `operator()` and `prime` through the public wrapper.

## Control Flow
Construction validates samples and solves an augmented linear system with endpoint derivatives. Evaluation normalizes the query, determines the few active quadratic basis indices, and sums basis or derivative contributions over that compact support.

## Dependencies
Uses `<vector>`, `<cmath>`, and `<stdexcept>`. Direct include scan for this 209-line file: `#include <vector>`, `#include <cmath>`, `#include <stdexcept>`

## Integration Points
Backs `cardinal_quadratic_b_spline.hpp`; it is the lower-order sibling of the cubic/quintic cardinal spline details.

## Risks
The quadratic support window includes half-integer shifts, so boundary index calculations are easy to break. Default endpoint handling may be less intuitive than interpolation users expect.

## Test/Build Signals
Tests should cover basis support boundaries, derivative endpoint constraints, uniform constant data, and invalid input such as NaNs or nonpositive spacing.
