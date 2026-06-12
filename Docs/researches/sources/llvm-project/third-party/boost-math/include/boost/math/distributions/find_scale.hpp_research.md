# Research: sources/llvm-project/third-party/boost-math/include/boost/math/distributions/find_scale.hpp

## Purpose

This header implements utilities for solving a distribution scale parameter from a desired random variable value, probability, and location. It targets scaled Boost.Math distributions where a standardized quantile can be stretched from a location to match a specified probability statement.

## Important APIs/Data Structures

- `find_scale<Dist, Policy>(z, p, location, pol)` computes scale with an explicit policy.
- `find_scale<Dist>(z, p, location)` forwards to the default policy.
- `find_scale<Dist>(complement(z, q, location, policy))` computes scale using complemented quantiles and explicit policy.
- `find_scale<Dist>(complement(z, q, location))` computes scale using complemented quantiles and default policy.
- Static assertions require `Dist` to satisfy `tools::is_distribution` and `tools::is_scaled_distribution`.

## Control Flow

The direct overload validates probability, target value `z`, and `location`, then calculates `(z - location) / quantile(Dist(), p)`. If the result is non-positive, it raises a policy evaluation error with a hint that the caller may have intended a complement.

The default overload forwards to the direct overload with `policies::policy<>`. Complement overloads unpack the complemented wrapper, validate the complement probability, `z`, and location, then divide by `quantile(complement(Dist(), q))`. They also raise an evaluation error for non-positive computed scale.

## Dependencies

The header depends on distribution forward declarations, complement wrapper types, policy/error-handling utilities, distribution traits, `BOOST_ASSERT`, and `fpclassify.hpp`.

## Integration Points

The functions are generic helpers layered over each distribution's `quantile` and complemented `quantile` support. They assume `Dist()` represents the standard form of a scaled distribution. They are useful in parameter-estimation or design calculations where a caller wants to choose a scale so that a threshold has a target lower- or upper-tail probability.

## Risks

The computation can divide by zero if the standardized quantile at `p` is zero, with behavior depending on the floating type and policy path. Endpoint probabilities can delegate to distribution-specific infinities or overflow errors. The source contains several compound validation conditions using `&&` after a `false ==` comparison; tests should confirm both probability and value checks are reached as intended. A non-positive result is reported but still returned if the policy does not throw, so callers must treat policy behavior carefully.

## Test/Build Signals

This header is exercised when templates instantiate against concrete scaled distributions such as normal, Cauchy, or extreme value. Tests should verify direct and complement branches, invalid probability and non-finite inputs, non-positive result handling, and round-trip consistency by constructing the resulting distribution scale and checking the requested probability. No build or test command was run for this report.
