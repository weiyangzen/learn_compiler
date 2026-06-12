# Research: sources/llvm-project/third-party/boost-math/include/boost/math/differentiation/lanczos_smoothing.hpp

## Purpose
This header implements discrete Lanczos smoothing derivative filters for sampled data. It supports first and second derivatives from random-access containers while handling interior and boundary regions with different precomputed filters.

## Important APIs/Data Structures
- `detail::discrete_legendre<Real>` evaluates discrete Legendre polynomials and their first and second derivatives through recurrences.
- `detail::interior_velocity_filter`, `boundary_velocity_filter`, and `acceleration_filter` build reusable filter coefficients.
- `discrete_lanczos_derivative<Real, order>` owns interior filters, boundary filters, and sample spacing.
- `operator()(v, i)`, `operator()(v, w)`, and `operator()(v)` evaluate one point, write an output container, or return a new transformed container.

## Control Flow
Construction validates positive spacing and approximation-order bounds, then precomputes filters. For `float` and `double`, filters are computed in `long double` and cast back. Evaluation picks an interior centered stencil when enough neighboring samples exist; otherwise it uses the corresponding left or right boundary filter. First derivatives negate the reflected right-boundary result, while second derivatives use symmetric acceleration filters.

## Dependencies
The header requires C++17 features including `if constexpr`, `std::is_integral_v`, and class template behavior guarded by Boost config checks. It includes `<cmath>`, `<vector>`, `<string>`, `<stdexcept>`, `<type_traits>`, and `boost/math/tools/assert.hpp`.

## Integration Points
It lives in `boost::math::differentiation` and is intended for denoising differentiation over random-access containers whose `value_type` exactly matches `Real`. It uses Boost assertion macros for constructor and recurrence invariants, and standard exceptions for runtime container misuse.

## Risks
Only derivative orders 1 and 2 are implemented; higher orders assert false. The class is deliberately non-copyable because filters may be large. It rejects in-place transforms by comparing the first element addresses, which assumes non-empty containers. Boundary filters require input length at least the filter length, so small vectors throw.

## Test/Build Signals
Builds need C++17 or later; non-C++17 Boost configurations produce a preprocessor error. Tests should cover first and second derivative construction, boundary and interior indices, full-vector transforms, move-only behavior, in-place rejection, too-short input, and out-of-bounds point access.
