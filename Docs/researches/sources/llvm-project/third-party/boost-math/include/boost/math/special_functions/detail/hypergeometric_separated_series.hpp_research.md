# Research: sources/llvm-project/third-party/boost-math/include/boost/math/special_functions/detail/hypergeometric_separated_series.hpp

## Purpose
This header contains an alternate `1F1` series summation form that keeps numerator and denominator products separated before taking their ratio.

## Important APIs/Data Structures
The only API is `hypergeometric_1F1_separated_series(a,b,z,pol)`. It tracks `denom`, `numer`, `a_pochhammer`, `z_pow`, `intermediate_result`, and `result`.

## Control Flow
The function starts at result 1 and iteratively increments `N`. Each step multiplies both numerator and denominator by `(b+N-1)*N`, adds the next `a`-Pochhammer times `z` power contribution to the numerator, and computes `result = numer / denom`. It stops when the change from the previous result is below policy epsilon or the max iteration counter expires.

## Dependencies
The file has no explicit includes. It expects policy iteration helpers, policy epsilon, standard `fabs`, and `BOOST_MATH_STD_USING` to be visible from the including context.

## Integration Points
This is a specialized alternative to the generic `1F1` series. It may be useful where separating products avoids some intermediate fraction churn, but it is not as defensive as the checked series implementation.

## Risks
There is no error raised when the loop exhausts `max_iter`; it simply returns the last result. `denom` and `numer` can overflow or underflow because there is no dynamic scaling. Denominator parameter poles are not checked locally.

## Test/Build Signals
Tests should compare to `hypergeometric_1F1_generic_series` and checked series for small and moderate inputs. Slow convergence and overflow-prone parameter sets should be tested to verify dispatchers avoid this helper outside safe domains.
