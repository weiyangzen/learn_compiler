# Research: sources/llvm-project/third-party/boost-math/include/boost/math/distributions/detail/common_error_handling.hpp

## Purpose
This detail header centralizes common validation helpers for Boost.Math distributions. It standardizes policy-driven domain errors for probabilities, degrees of freedom, scale, location, random variates, noncentrality, and generic finite parameters.

## Important APIs/Data Structures
- `check_probability` enforces finite probability in `[0, 1]`.
- `check_df` and `check_df_gt0_to_inf` validate degrees of freedom.
- `check_scale`, `check_location`, `check_x`, `check_x_not_NaN`, `check_x_gt0`, and `check_positive_x` validate common distribution parameters.
- `check_non_centrality` imposes noncentrality bounds tied to root-iteration limits.
- `check_finite` validates generic finite parameters.

## Control Flow
Each helper receives a function name, argument value, result pointer, and policy. On invalid input it writes a policy-raised domain error into `*result` and returns `false`; otherwise it returns `true`. Callers generally short-circuit on a false return.

## Dependencies
The file depends on Boost config, numeric limits, policy error handling, and floating-point classification helpers. It includes MSVC warning pragmas for unreachable-code warnings from policy error paths.

## Integration Points
Many distribution headers include this file and mix these generic checks with distribution-specific validation. The helpers are in `boost::math::detail`, so they form shared internal infrastructure rather than public distribution APIs.

## Risks
Changing messages or accepted domains affects many distributions and tests. Some distributions intentionally allow infinities for `x`, so they must avoid `check_x` until after their own infinity special cases. `check_non_centrality` uses a conservative upper limit involving `long long` max and max root iterations.

## Test/Build Signals
Tests should exercise each helper through representative distributions and policy configurations. Build signals include GPU macro compatibility and MSVC warning behavior.
