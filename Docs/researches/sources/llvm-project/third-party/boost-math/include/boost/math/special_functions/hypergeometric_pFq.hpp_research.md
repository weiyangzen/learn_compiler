# Research: sources/llvm-project/third-party/boost-math/include/boost/math/special_functions/hypergeometric_pFq.hpp

## Purpose
This header exposes a generic checked-series evaluator for generalized hypergeometric functions `pFq`, plus optional precision-targeted evaluation for variable-precision real types when exceptions are enabled.

## Important APIs/Data Structures
- `hypergeometric_pFq(const Seq& aj, const Seq& bj, const Real& z, Real* p_abs_error, const Policy&)`.
- Convenience overloads for default policy and `std::initializer_list`.
- `detail::pFq_termination_exception` and `detail::timed_iteration_terminator` support precision-targeted retries.
- `scoped_precision<T>` temporarily adjusts default precision for multiprecision-like types.
- `hypergeometric_pFq_precision` retries with increasing precision until requested decimal digits are obtained or a timeout/iteration limit is reached.

## Control Flow
The main API normalizes policy promotion, calls `detail::hypergeometric_pFq_checked_series_impl`, rescales the result and norm by `exp(scale)`, stores an absolute error estimate when requested, and narrows the result. The precision API starts above the requested decimal precision, raises all argument precisions, evaluates with a timed terminator, estimates cancellation from `norm / result`, and increases precision until sufficient digits remain. Evaluation errors double the working precision; timeouts or iteration exhaustion become `evaluation_error`.

## Dependencies
The file depends on `detail/hypergeometric_pFq_checked_series.hpp`, Boost exception utilities, `<chrono>`, and `<initializer_list>`. The precision path also uses containers and precision methods supplied by the real type.

## Integration Points
`pFq` is the generic fallback layer for hypergeometric computations and shares checked-series infrastructure with specialized hypergeometric headers. The initializer-list overloads provide a convenient public API for small parameter sets.

## Risks
Series convergence and cancellation can be severe for general `pFq`. The precision API assumes the real type has `precision()` and `default_precision()` methods. Timeout behavior depends on wall-clock measurement and exceptions being enabled.

## Test/Build Signals
Tests should cover sequence and initializer-list overloads, absolute error output, scaling for large positive or negative terms, policy iteration limits, precision retries with multiprecision types, and no-exception builds where the precision helper is absent.
