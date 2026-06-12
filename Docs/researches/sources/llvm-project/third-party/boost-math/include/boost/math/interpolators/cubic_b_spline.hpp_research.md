# Research: sources/llvm-project/third-party/boost-math/include/boost/math/interpolators/cubic_b_spline.hpp

## Purpose
Provides the older public cubic B-spline interpolator wrapper and marks it deprecated in favor of the cardinal cubic B-spline header.

## Important APIs/Data Structures
`cubic_b_spline<Real>` constructs from bidirectional sample iterators with endpoint derivatives, start, and spacing; public calls mirror `cardinal_cubic_b_spline` with value, derivative, second derivative, and primitive operations.

## Control Flow
The wrapper delegates all numerical work to `detail::cubic_b_spline_imp<Real>`. A deprecation header is included so clients receive migration guidance while retaining source compatibility.

## Dependencies
Includes `detail/cubic_b_spline_detail.hpp` and `boost/math/tools/header_deprecated.hpp`. Direct include scan for this 91-line file: `#include <boost/math/interpolators/detail/cubic_b_spline_detail.hpp>`, `#include <boost/math/tools/header_deprecated.hpp>`

## Integration Points
Maintains backward compatibility for code using the pre-cardinal naming while relying on the same style of detail implementation as the cardinal cubic variant.

## Risks
Primary risk is compatibility churn: users should migrate to `cardinal_cubic_b_spline`, but behavioral changes in the shared detail logic can still affect deprecated callers.

## Test/Build Signals
Build should emit or tolerate the intended deprecation signal. Regression tests should compare results with `cardinal_cubic_b_spline` for equivalent inputs.
