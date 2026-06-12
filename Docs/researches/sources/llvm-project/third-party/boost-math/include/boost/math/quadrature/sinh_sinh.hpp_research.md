# Research: sources/llvm-project/third-party/boost-math/include/boost/math/quadrature/sinh_sinh.hpp

## Purpose

This header exposes sinh-sinh double-exponential quadrature for integrals over the entire real line. It is the companion algorithm that `exp_sinh` recommends for doubly infinite domains.

## Important APIs/Data Structures

- `boost::math::quadrature::sinh_sinh<Real, Policy>` stores a shared `detail::sinh_sinh_detail<Real, Policy>`.
- The constructor accepts `max_refinements`, defaulting to `9`.
- `integrate(f, tol, error, L1, levels)` forwards to the detail implementation and returns `decltype(f(Real{}))`.
- Under `BOOST_MATH_ENABLE_CUDA`, the free device function `sinh_sinh_integrate` forwards to `detail::sinh_sinh_integrate_impl`.

## Control Flow

The host class does no endpoint dispatch because the algorithm's domain is fixed to the whole real line. Construction creates the reusable detail object, and each integration call forwards the callable, tolerance, optional error estimate, optional L1 norm, and optional refinement-level output. CUDA support mirrors this with a single forwarding function.

## Dependencies

The header depends on Boost configuration, precision, integer aliases, `detail/sinh_sinh_detail.hpp`, and policy error handling. Host-only portions also include `<cmath>`, `<limits>`, and `<memory>`.

## Integration Points

The wrapper is a public facade over `detail::sinh_sinh_detail` and participates in the Boost.Math quadrature family as the whole-real-line double-exponential rule. It integrates with CUDA builds through the conditional device helper and with policy behavior through the detail implementation.

## Risks

The public wrapper does not perform return-type or tolerance validation itself, so those guarantees depend on the detail implementation. Host class availability is guarded by `!BOOST_MATH_HAS_NVRTC`, which can change API visibility in CUDA compilation modes. Since the class owns a shared detail object, copies share refinement configuration and cached data.

## Test/Build Signals

Useful tests include known full-line integrals, optional `error`, `L1`, and `levels` output population, and compile coverage for host and CUDA modes. Cross-checks against `tanh_sinh` transformed full-line integrations can reveal regressions in the detail implementation.
