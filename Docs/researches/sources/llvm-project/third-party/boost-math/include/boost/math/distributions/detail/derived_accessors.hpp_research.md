# Research: sources/llvm-project/third-party/boost-math/include/boost/math/distributions/detail/derived_accessors.hpp

## Purpose
This detail header provides generic distribution accessors that can be derived from a distribution’s core `pdf`, `cdf`, `quantile`, `mean`, and variance-related functions. Distribution headers include it at the end so two-phase lookup can see distribution-specific overloads first.

## Important APIs/Data Structures
Important APIs include generic `standard_deviation`, fallback `variance`, `hazard`, `chf`, `coefficient_of_variation`, mixed-argument forwarding overloads for `pdf`, `logpdf`, `cdf`, `logcdf`, and `quantile`, complement forwarding overloads for `complemented2_type`, and default `median` as `quantile(d, 0.5)`.

There are no new data structures beyond type aliases inside functions.

## Control Flow
Derived accessors are simple formula wrappers. `standard_deviation` calls `sqrt(variance(dist))`; fallback `variance` squares `standard_deviation(dist)`. `hazard` computes `pdf / complement CDF` with an overflow check and a zero-density guard. `chf` computes `-log(complement CDF)`. Mixed-type overloads cast incoming values to the distribution value type and call the distribution-specific function.

## Dependencies
The header depends on Boost.Math config and assertions, standard math functions when not in NVRTC, complement wrappers from distribution headers, tools numeric limits, and policy error handling symbols available through included distribution context.

## Integration Points
Distribution headers include this file after their own overloads. It fills in common APIs and makes mixed-argument calls work without each distribution defining every overload. It is a sensitive integration point for overload resolution.

## Risks
If a distribution defines neither `variance` nor `standard_deviation`, the generic two functions recursively call each other until stack exhaustion. Including this header before distribution-specific overloads can also cause lookup failures or recursion. `coefficient_of_variation` can still divide by zero if the distribution mean is zero and policy checks do not intercept it.

## Test/Build Signals
Tests should compile distributions that specialize variance only, standard deviation only, and both. Runtime tests should cover hazard overflow, zero density, mixed numeric argument forwarding, complement forwarding, and default median behavior.
