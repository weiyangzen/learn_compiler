# Research: sources/llvm-project/third-party/boost-math/include/boost/math/distributions/hyperexponential.hpp

## Purpose

This header implements the hyperexponential distribution as a finite mixture of exponential phases. Each phase has a probability weight and rate, and the distribution functions are weighted sums of the corresponding exponential distribution functions.

## Important APIs/Data Structures

- `hyperexponential_distribution<RealT, PolicyT>` stores `std::vector<RealT> probs_` and `std::vector<RealT> rates_`.
- `typedef hyperexponential_distribution<double> hyperexponential` is the double-precision alias.
- Constructors support a default one-phase exponential, probability/rate iterator pairs, probability/rate ranges, rate-only iterators or ranges with uniform probabilities, and initializer lists.
- Accessors return copies: `probabilities()`, `rates()`, and `num_phases()`.
- `hyperexp_detail::normalize` normalizes probability vectors and adjusts the final element to force a sum of one.
- Validation helpers check probability ranges and sum, positive finite rates, equal vector lengths, non-negative `x`, and valid probabilities.
- Public functions include `range`, `support`, `pdf`, `cdf`, `quantile`, complemented `cdf` and `quantile`, `mean`, `variance`, `skewness`, `kurtosis`, `kurtosis_excess`, and `mode`.

## Control Flow

Constructors populate vectors, normalize probabilities where needed, then validate size compatibility, probability constraints, and positive rates. Rate-only constructors create equal weights before normalization.

`pdf`, `cdf`, and complemented `cdf` validate `x`, copy the probability and rate vectors from the distribution, then loop over phases. Each loop constructs an `exponential_distribution` for the phase rate and accumulates `probability * phase_result`. Mean does the same with phase means. Variance and higher moments use direct sums of inverse powers of rates.

There is no closed-form quantile. `quantile_impl` validates probability, forms an initial guess as the weighted sum of exponential quantiles, returns the guess directly for a one-phase distribution, and otherwise calls `detail::generic_quantile` with a forwarding policy. The result is narrowed back to `RealT` through policy-aware checked narrowing.

## Dependencies

The header depends on C++03 warning support, complement support, common error handling, `exponential_distribution`, policies, `fpclassify`, precision tools, root tools, `is_detected`, standard containers/iterators/numeric utilities, type traits, and initializer lists. It includes `derived_accessors.hpp` and `generic_quantile.hpp` after defining distribution-specific accessors.

## Integration Points

Hyperexponential behavior is built directly on the existing Boost.Math exponential distribution and generic quantile solver. It participates in the complement framework and the free-function distribution API. Constructors are designed to accept standard containers and iterator pairs, making it easy to integrate with caller-owned vectors or arrays.

## Risks

Accessors return vectors by value, so every distribution operation copies both probability and rate arrays before looping. Probability normalization accepts empty vectors initially, relying on later validation to report errors. Quantile accuracy and performance depend on the initial guess and generic root solver, especially for mixtures with widely separated rates. The support function returns `min_value` rather than zero as the lower supported value, which may be surprising for a non-negative distribution. Mixture moments can overflow for very small rates.

## Test/Build Signals

Tests should cover every constructor shape, probability normalization, mismatched vector sizes, invalid probabilities and rates, one-phase equivalence to `exponential_distribution`, multi-phase PDF/CDF weighted sums, complemented tails, generic quantile round trips, and moment formulas for known mixtures. No build or test command was run for this report.
