# Research: sources/llvm-project/third-party/boost-math/include/boost/math/quadrature/trapezoidal.hpp

## Purpose

This header implements adaptive trapezoidal integration for finite intervals. It is best suited to periodic functions over a period or functions whose derivatives vanish at the endpoints, while still converging slowly for general bounded continuous functions.

## Important APIs/Data Structures

- `trapezoidal(F f, Real a, Real b, Real tol, std::size_t max_refinements, Real* error_estimate, Real* L1, const Policy& pol)` is the policy-aware implementation.
- `trapezoidal(F f, Real a, Real b, Real tol, std::size_t max_refinements, Real* error_estimate, Real* L1)` uses the default Boost policy.
- The return type is `decltype(f(Real{}))`, and integral return types are rejected with `static_assert`.
- Optional outputs report the final absolute difference estimate and L1 norm estimate.

## Control Flow

The implementation rejects non-finite endpoints, returns zero for equal endpoints, and recursively negates reversed intervals. It evaluates the initial two trapezoidal levels, then refines by halving the spacing and sampling only newly introduced odd-indexed nodes. The loop always reaches at least five levels to reduce premature convergence, then continues while below `max_refinements` and the estimated error exceeds `tol * L1`. Final error and L1 values are written if requested.

## Dependencies

The header uses `<cmath>`, `<limits>`, `<utility>`, `<stdexcept>`, Boost constants, Boost floating-point classification, Boost policy error handling, and the C++03 warning helper.

## Integration Points

The function is used directly by callers and by `wavelet_transforms.hpp` to compute Daubechies wavelet transform integrals over compact wavelet support. It integrates with Boost policy error handling for invalid finite-domain requirements and supports real or complex floating return types through the generic `K` result.

## Risks

The stopping criterion can be fooled by functions with missed localized structure despite the five-level minimum. The method is inefficient for many non-periodic functions compared with Simpson, Romberg, or double-exponential rules. `max_refinements` controls both runtime and accuracy, and `1u << k` can become problematic if users pass very large refinement counts. L1/error estimates are heuristic differences between refinement levels, not rigorous bounds.

## Test/Build Signals

Useful tests include periodic functions over exact periods, reversed and zero-width intervals, non-finite endpoint policy errors, complex-valued integrands, and convergence behavior as `max_refinements` changes. Integration tests through `daubechies_wavelet_transform` exercise the public default-policy overload.
