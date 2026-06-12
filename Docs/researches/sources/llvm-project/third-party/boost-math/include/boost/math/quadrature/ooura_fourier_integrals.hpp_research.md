# Research: sources/llvm-project/third-party/boost-math/include/boost/math/quadrature/ooura_fourier_integrals.hpp

## Purpose

This header exposes Ooura-Mori double-exponential formulas for Fourier sine and cosine integrals. It is a public wrapper over detail implementations that own node generation, weighting, and convergence behavior.

## Important APIs/Data Structures

- `ooura_fourier_sin<Real>` stores `std::shared_ptr<detail::ooura_fourier_sin_detail<Real>>`.
- `ooura_fourier_cos<Real>` stores `std::shared_ptr<detail::ooura_fourier_cos_detail<Real>>`.
- Constructors accept `relative_error_tolerance`, defaulting to `tools::root_epsilon<Real>()`, and `levels`, defaulting to `sizeof(Real)`.
- `integrate(F const& f, Real omega)` returns `std::pair<Real, Real>`, representing the estimate and an associated diagnostic/error value as defined by the detail implementation.
- The sine wrapper exposes debug/unit-test accessors for big/little nodes and their weights.

## Control Flow

Construction allocates the corresponding detail object with tolerance and level count. Public integration simply forwards the integrand and angular frequency `omega` to the detail object. The sine debug accessors return references from the detail implementation without additional transformation.

## Dependencies

The header includes `<memory>` and `boost/math/quadrature/detail/ooura_fourier_integrals_detail.hpp`. It relies on the detail header for vector declarations, `tools::root_epsilon`, node storage, and the actual numerical algorithm.

## Integration Points

This is the stable public include for Ooura Fourier integrators. It integrates with unit tests through sine node/weight accessors and with user code through simple callable-plus-frequency `integrate` methods. Any ABI or behavior changes are primarily controlled by the detail classes.

## Risks

Because this header is mostly forwarding, most numerical risk is hidden in the detail implementation. The shared-pointer ownership makes wrapper copies cheap but means multiple wrapper copies share generated nodes and configuration. The cosine wrapper lacks the debug accessors present on the sine wrapper, so tests may have asymmetric visibility. Frequency edge cases such as `omega == 0` must be verified in the detail layer.

## Test/Build Signals

Tests should compile both sine and cosine wrappers, integrate known Fourier-type functions, and inspect sine node/weight tables for expected sizes when levels vary. Build signals include template instantiation with `float`, `double`, and extended precision where available.
