# Research: sources/llvm-project/third-party/boost-math/include/boost/math/quadrature/detail/ooura_fourier_integrals_detail.hpp

## Purpose

`ooura_fourier_integrals_detail.hpp` implements the detail-layer node, weight, and adaptive refinement machinery used by Boost.Math's Ooura-Mori double-exponential quadrature for Fourier-type sine and cosine integrals. It precomputes transformed quadrature nodes for multiple mesh levels, evaluates user callables at scaled nodes, and estimates convergence by comparing successive levels.

## Important APIs and Data Structures

- `ooura_eta<Real>(x, alpha)` returns the Ooura-Mori transform argument `eta` and derivative `eta_prime`, using an `expm1` branch near zero to reduce cancellation.
- `calculate_ooura_alpha<Real>(h)` computes the mesh-dependent `alpha` parameter from Ooura-Mori equation 3.6.
- `ooura_sin_node_and_weight<Real>(n, h, alpha)` computes a sine-rule node and weight, including a special `n == 0` formula from Wuttke's Fourier transform analysis.
- `ooura_cos_node_and_weight<Real>(n, h, alpha)` computes a cosine-rule node and weight for half-shifted indices.
- `ooura_fourier_sin_detail<Real>` and `ooura_fourier_cos_detail<Real>` own precomputed level rows: `big_nodes_`/`bweights_` for `n >= 0` and `little_nodes_`/`lweights_` for `n < 0`.
- Each detail class stores `rel_err_goal_`, `requested_levels_`, and an adaptive `starting_level_`; when `BOOST_MATH_HAS_THREADS` is enabled, appending level data is mutex-protected and `starting_level_` is atomic.

## Control Flow

Construction validates that the requested relative error is at least twice machine epsilon, reserves per-level vectors, and precomputes the requested number of levels. For `float` and `double`, node/weight generation is promoted to `double` or `long double` respectively before casting back to `Real`; other types use their own precision.

`add_level()` computes `h = 1 / 2^i`, derives `alpha`, then walks positive and negative integer indices until the current weight falls below a relative cutoff. Positive-index nodes are stored as "big" nodes, while negative-index nodes are stored as "little" nodes; generation also stops on nonpositive sine nodes, negative cosine nodes, repeated fused nodes, or NaN nodes in the sine path.

`integrate(f, omega)` handles sign and zero-frequency cases, evaluates `estimate_integral()` at successive precomputed levels, and returns when the level-to-level difference is within `rel_err_goal_ * max(abs(I0), abs(I1))`. If precomputed levels are exhausted, both classes add up to four additional levels, then return the last estimate and error signal. Final quadrature values are divided by `omega` because nodes are evaluated at `node / omega`.

## Dependencies

The header depends on standard `<utility>`, `<vector>`, and optional thread primitives from `<mutex>` and `<atomic>`. It uses Boost.Math special functions `expm1`, `sin_pi`, `cos_pi`, constants such as `pi<Real>()`, and Boost configuration macros from `boost/math/tools/config.hpp`. Instrumented builds also write diagnostics with `std::cout`, formatting manipulators, and numeric limits.

The formulas are tied to Ooura and Mori's double-exponential Fourier quadrature paper and include comments referencing Wuttke's stretched-exponential Fourier transform implementation for the sine `n == 0` endpoint treatment.

## Integration Points

This detail header is intended to be included by public Boost.Math quadrature wrappers for Ooura Fourier sine and cosine integration. The classes accept arbitrary function objects through templated `integrate()` methods and expose sine-rule node/weight vectors through const accessors, allowing higher-level APIs or tests to inspect precomputed tables.

Thread-aware integration is limited to safe appends of lazily added levels and an atomic starting-level hint. Public wrappers must still respect that the user callable `f` is invoked directly from `estimate_integral()` and is responsible for its own side effects, domain handling, and thread-safety.

## Risks

The code is numerically sensitive: node and weight formulas involve exponentials, `expm1`, trigonometric functions of nearly integral arguments, and cancellation-prone ratios. Comments identify `sin_pi` accuracy as a major weight-error source. The `1 << i` expressions can overflow for very large level indices before conversion to `size_t` or `PreciseReal`, so public callers should keep `levels` bounded.

Adaptive error reporting has edge cases. In the sine class, `relative_error_estimate` is initialized to NaN and not updated on the exhausted-level fallback, so failure to converge can return NaN even after computing absolute differences. In both classes, `scale` can be zero or NaN for zero-valued successive estimates, making `absolute_error_estimate / scale` undefined. Additional-level loops increment a local `ii` inside a loop whose condition is driven by `big_nodes_.size()`, which is harmless for termination but makes the local increment redundant.

Memory consumption can grow quickly because each level stores full node and weight rows for both regimes. The stopping conditions try to truncate negligible weights and shrink vectors, but slow decay or high precision can still produce large tables.

## Test and Build Signals

Build signals include successful template instantiation for `float`, `double`, `long double`, and multiprecision-like `Real` types, both with and without `BOOST_MATH_HAS_THREADS`, and optional `BOOST_MATH_INSTRUMENT_OOURA` diagnostics. Since the header uses `std::numeric_limits`, type traits, domain errors, and formatting manipulators without including every corresponding standard header directly, integration builds should confirm required includes are available through the including public headers.

Runtime test signals should cover known Fourier sine and cosine transforms across positive, negative, and zero `omega` values; convergence before and after lazy additional levels; singular or large behavior near zero for sine "little" nodes; rapidly decaying functions at infinity; and repeated concurrent `integrate()` calls that force level extension. Numerical tests should compare returned integrals and error estimates against high-precision references and check that generated node rows stay positive where required and do not contain fused or NaN entries.
