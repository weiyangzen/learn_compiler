# Research: sources/llvm-project/third-party/boost-math/include/boost/math/quadrature/exp_sinh.hpp

## Purpose

This header exposes Boost.Math's exp-sinh double-exponential quadrature wrapper for half-infinite intervals. It is intended for integrals on `[a, +infinity)` or `(-infinity, b]`, and deliberately rejects finite intervals and full real-line intervals with policy-controlled domain errors that point users toward `tanh_sinh` or `sinh_sinh`.

## Important APIs/Data Structures

- `boost::math::quadrature::exp_sinh<Real, Policy>` stores a shared `detail::exp_sinh_detail<Real, Policy>` implementation configured by `max_refinements`.
- `integrate(f, a, b, tol, error, L1, levels)` dispatches based on endpoint classification and returns `decltype(f(Real{}))`.
- `integrate(f, tol, error, L1, levels)` integrates the canonical half-infinite domain expected by the detail implementation.
- When `BOOST_MATH_ENABLE_CUDA` is enabled, free `__device__` overloads `exp_sinh_integrate` mirror the host endpoint dispatch and call `detail::exp_sinh_integrate_impl`.

## Control Flow

The bounded overload first rejects NaN endpoints. A finite left endpoint with an infinite right endpoint either calls the detail integrator directly when `a == 0`, or wraps `f(t + a)` to shift the half-line to zero. A finite right endpoint with an infinite left endpoint wraps `f(b - t)`. A doubly infinite interval raises a domain error instructing use of `sinh_sinh`; all remaining finite cases raise a domain error instructing use of `tanh_sinh`. The canonical overload rejects unusually large tolerances (`abs(tolerance) > 1`) before delegating.

## Dependencies

The public host path depends on `boost/math/quadrature/detail/exp_sinh_detail.hpp`, Boost policies, Boost numeric tools, `<memory>`, `<cmath>`, `<limits>`, and `<string>`. CUDA paths additionally include Boost type traits, integer aliases, precision helpers, policies, and constants.

## Integration Points

This header is a thin facade over `detail::exp_sinh_detail`; accuracy, refinement, error estimation, and the node generation live in the detail header. It integrates with Boost.Math policy error handling, optional CUDA device integration, and the wider quadrature family by enforcing domain-specific algorithm selection.

## Risks

The public interface relies on interpreting endpoints at or beyond `tools::max_value<Real>()` as infinite, so callers using very large finite bounds may accidentally select an infinite-domain transform. Integral return types are rejected at compile time, but problematic floating/complex integrands can still fail inside the detail algorithm. The tolerance sanity check only exists on the canonical overload. Host support is disabled under `BOOST_MATH_HAS_NVRTC`, which can affect builds that expect the class interface while compiling CUDA runtime code.

## Test/Build Signals

Useful signals are compile-only coverage for host and CUDA overload visibility, domain-error tests for NaN, finite, and doubly infinite endpoints, and numerical tests against simple half-line integrals such as exponential decay. Build coverage should include policy configurations and non-integral return types, including complex-valued integrands if supported by the detail implementation.
