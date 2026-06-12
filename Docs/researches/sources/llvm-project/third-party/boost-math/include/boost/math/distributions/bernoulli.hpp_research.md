# Research: sources/llvm-project/third-party/boost-math/include/boost/math/distributions/bernoulli.hpp

## Purpose
This header implements the Bernoulli distribution for a single trial with success probability `p`. It exposes PMF, CDF, complement, quantile, and simple statistics for outcomes `0` and `1`.

## Important APIs/Data Structures
- `bernoulli_distribution<RealType, Policy>` stores `m_p`.
- `bernoulli` is a `double` typedef.
- `bernoulli_detail` validates success fraction, outcome `k`, and probabilities.
- Free functions provide `range`, `support`, `mean`, `variance`, `pdf`, `cdf`, `quantile`, `mode`, `skewness`, `kurtosis`, and `kurtosis_excess`.

## Control Flow
The constructor validates `p` according to the policy's constructor checking. Runtime operations validate the distribution and require `k` to be exactly `0` or `1`. `pdf` returns `1 - p` or `p`; `cdf` returns `1 - p` at `0` and `1` at `1`; complement and quantile invert those two cases directly.

## Dependencies
The header uses Boost config, tuple, type-traits and promotion helpers, complement wrappers, common probability checking, floating-point classification, and policy error handling. It includes distribution forward declarations outside NVRTC builds.

## Integration Points
Bernoulli mirrors the binomial distribution with `n = 1` but implements its own exact two-point formulas. The final include of `detail/derived_accessors.hpp` adds generic derived accessors and mixed-type forwarding.

## Risks
The API enforces `k == 0 || k == 1`, so callers expecting the broader discrete-distribution convention for non-integral values will receive domain errors. Skewness and kurtosis divide by `p` and `1 - p`, so edge probabilities `0` and `1` are risky even though they are valid constructor inputs.

## Test/Build Signals
Tests should cover `p` at `0`, `0.5`, and `1`, all outcome branches, complement CDF and quantile behavior, invalid `k`, invalid probabilities, and policy-controlled constructor versus method validation.
