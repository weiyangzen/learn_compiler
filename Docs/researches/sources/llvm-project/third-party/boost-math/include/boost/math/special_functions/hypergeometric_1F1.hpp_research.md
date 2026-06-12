# Research: sources/llvm-project/third-party/boost-math/include/boost/math/special_functions/hypergeometric_1F1.hpp

## Purpose
This header implements Kummer's confluent hypergeometric function `1F1(a; b; z)`, its regularized form, and logarithmic forms with optional sign output. It is a complex dispatcher over many region-specific algorithms.

## Important APIs/Data Structures
- Public APIs: `hypergeometric_1F1`, `hypergeometric_1F1_regularized`, `log_hypergeometric_1F1`, and `log_hypergeometric_1F1(..., int* sign, ...)`.
- Core internals: `detail::hypergeometric_1F1_imp`, `hypergeometric_1F1_regularized_imp`, `log_hypergeometric_1F1_imp`, and `hypergeometric_1F1_divergent_fallback`.
- Included algorithm modules cover generic and checked series, asymptotics, rational approximations, recurrence, ratio methods, Pade forms, Bessel forms, scaled series, addition theorems, large `a,b,z`, and negative-`b` region logic.

## Control Flow
The main implementation handles trivial `z == 0` and `a == 0`, rejects indeterminate negative-integer `b`, and applies numerous special cases such as `a == -1`, `a == b`, `b - a == -1`, and `(a, b) == (1, 2)`. It uses Kummer transformations to move difficult negative-`z` regions, asymptotic large-`z` series when appropriate, rational approximations for small `a*z/b`, recurrence or Tricomi/Bessel-style paths for divergent starts, large-`a,b,z` helpers for positive growth, and finally checked or generic series. A `log_scaling` accumulator delays exponentiation to avoid overflow. Regularized and log APIs reuse the same core and adjust by `lgamma(b)` or `log(abs(result))`.

## Dependencies
The file depends on Boost policies and a large set of hypergeometric detail headers, plus `lgamma` from `gamma.hpp` through included dependencies. It relies on Boost.Math promotion, checked narrowing, and policy iteration limits.

## Integration Points
This is a dispatcher layer binding many detail algorithms into stable public APIs. It shares checked-series infrastructure with `pFq` and uses gamma functions for regularization and sign handling.

## Risks
The many empirical region boundaries are the primary maintenance risk. Negative `b`, negative `z`, and near-cancellation regions can be highly unstable. Recurrence fallbacks may be expensive and policy iteration limits can change behavior. `thread_local` scaling constants may affect unusual runtime environments.

## Test/Build Signals
Tests should cover the explicit special cases, negative integer `b` handling, Kummer transformation regions, divergent-series fallbacks, regularized scaling with signed gamma, log output with sign, overflow boundaries, and comparisons against high-precision references across region thresholds.
