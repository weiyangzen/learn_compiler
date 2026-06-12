# Research: sources/llvm-project/third-party/boost-math/include/boost/math/distributions/hypergeometric.hpp

## Purpose

This header defines Boost.Math's `hypergeometric_distribution`, a discrete distribution for drawing `n` items without replacement from a population of size `N` with `r` defective/success/event items. It provides the standard Boost distribution surface: construction, accessors, `range`, `support`, `pdf`, `cdf`, complemented CDF, quantiles, and summary statistics.

## Important APIs/Data Structures

- `template <class RealType = double, class Policy = policies::policy<> > class hypergeometric_distribution` stores `m_n`, `m_N`, and `m_r` as `std::uint64_t`.
- `total()`, `defective()`, and `sample_count()` expose population size, event count, and draw count.
- `check_params()` validates `r <= N` and `n <= N`; `check_x()` validates the discrete support lower bound `max(0, n + r - N)` and upper bound `min(r, n)`.
- `pdf`, `cdf`, and complemented `cdf` are overloaded for exact `std::uint64_t` arguments and generic numeric arguments that must truncate exactly to an integer.
- `quantile` and complemented `quantile` return the integer variate as `RealType`.
- `mean`, `variance`, `mode`, `skewness`, `kurtosis_excess`, and `kurtosis` implement closed-form statistics.

## Control Flow

Construction stores the three unsigned parameters and immediately invokes `check_params`; policy error handling decides whether invalid input throws, returns a sentinel, or otherwise reports. `range` and `support` recompute the allowed discrete interval from the stored parameters.

For `pdf` and `cdf`, the unsigned overloads validate the distribution and `x`, then delegate to `boost::math::detail::hypergeometric_pdf`, `hypergeometric_cdf`, or `hypergeometric_quantile`. The generic overloads cast the incoming value to `RealType`, truncate via `lltrunc` under a normalized policy that ignores rounding errors, reject non-integer values, then dispatch to the unsigned overload.

Quantile calls validate probability through `detail::check_probability` and then call `detail::hypergeometric_quantile`, swapping `p` and `1 - p` for complemented probabilities. Summary-statistic functions are direct formulas over `r`, `n`, and `N`.

## Dependencies

The header depends on Boost.Math distribution support (`complement.hpp`, `detail/common_error_handling.hpp`, and `detail/derived_accessors.hpp`), the hypergeometric detail algorithms (`hypergeometric_pdf.hpp`, `hypergeometric_cdf.hpp`, `hypergeometric_quantile.hpp`), floating-point classification helpers, and `<cstdint>`.

## Integration Points

The type follows the Boost distribution customization pattern, so generic Boost.Math calls such as `pdf(dist, x)`, `cdf(complement(dist, x))`, `quantile(dist, p)`, and derived accessors can operate on it. The final include of `detail/derived_accessors.hpp` is intentionally placed after the free functions so two-phase lookup can find distribution-specific accessors.

## Risks

- `n + r` is evaluated as `std::uint64_t` before being cast to `std::int64_t` in lower-bound calculations, so extremely large values could be sensitive to unsigned overflow or implementation-defined narrowing.
- The formulas for variance, skewness, and kurtosis divide by terms such as `N - 1`, `N - 2`, `N - 3`, `r`, `n`, `N - r`, and `N - n`; the header does not add domain guards for all degenerate statistic cases.
- Generic `pdf`/`cdf` overloads reject non-integer variates, which is correct for the discrete distribution but depends on exact equality after conversion to `RealType`.
- The diagnostic string in `check_x()` says the variate must be `> 0`, while the implemented lower bound can be zero.

## Test/Build Signals

This is a header-only template implementation, so build coverage comes from translation units that instantiate the distribution and include the detail algorithm headers. Useful tests should exercise valid support edges, `r == 0`, `n == 0`, `r == N`, `n == N`, integer rejection in generic overloads, complemented CDF/quantile paths, and policy behavior for invalid parameters. Compiler coverage should include two-phase lookup-sensitive compilers because the header relies on the final `derived_accessors.hpp` include order.
