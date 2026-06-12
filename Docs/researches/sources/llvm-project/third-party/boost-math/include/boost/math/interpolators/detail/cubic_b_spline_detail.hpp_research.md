# Research: sources/llvm-project/third-party/boost-math/include/boost/math/interpolators/detail/cubic_b_spline_detail.hpp

## Purpose
Implements the deprecated cubic B-spline interpolator's numerical core.

## Important APIs/Data Structures
`cubic_b_spline_imp<Real>` owns coefficient vector `m_beta`, uniform-grid metadata, and endpoint derivative data. It exposes value, derivative, second derivative, and primitive evaluation methods.

## Control Flow
The constructor validates samples, assembles the same style of tridiagonal endpoint-constrained system as the cardinal cubic implementation, and solves for coefficients. Evaluation normalizes the query and accumulates compactly supported cubic basis contributions and derivative variants.

## Dependencies
Uses `<limits>`, `<cmath>`, `<vector>`, `<memory>`, Boost constants, and Boost fpclassify. Direct include scan for this 331-line file: `#include <limits>`, `#include <cmath>`, `#include <vector>`, `#include <memory>`, `#include <boost/math/constants/constants.hpp>`, `#include <boost/math/special_functions/fpclassify.hpp>`

## Integration Points
Backs `cubic_b_spline.hpp`, preserving old API behavior while the newer cardinal cubic header provides the preferred public name.

## Risks
Deprecated consumers still depend on this implementation, so changes must preserve legacy behavior. Boundary support indexing and endpoint derivative semantics are the main correctness risks.

## Test/Build Signals
Regression tests should compare this implementation to the cardinal cubic detail on equivalent data and verify deprecation does not hide compile or linkage failures.
