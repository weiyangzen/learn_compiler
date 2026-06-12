# Research: sources/llvm-project/third-party/boost-math/include/boost/math/distributions/find_location.hpp

## Purpose

This header provides utility functions for solving the location parameter of a scaled Boost.Math distribution from a desired random variable value, probability, and scale. It is intended for location-scale style distributions such as normal, lognormal, extreme value, Cauchy, and symmetric triangular distributions.

## Important APIs/Data Structures

- `find_location<Dist, Policy>(z, p, scale, pol)` computes the location using an explicit policy.
- `find_location<Dist>(z, p, scale)` forwards to the default `policies::policy<>`.
- `find_location<Dist>(complement(z, q, scale))` accepts a `complemented3_type` with default policy.
- `find_location<Dist>(complement(z, q, scale, policy))` accepts a `complemented4_type` with explicit policy.
- Static assertions require `Dist` to satisfy `tools::is_distribution` and `tools::is_scaled_distribution`.

## Control Flow

The explicit four-argument overload checks the distribution concepts at compile time, then validates `p`, `z`, and `scale` at runtime. Probability must be finite and in `[0, 1]`; `z` and `scale` must be finite. On success, it computes `z - quantile(Dist(), p) * scale`.

The default-policy overload is only a forwarding wrapper. The complement overloads unpack `z`, complement probability, and scale from `complemented3_type` or `complemented4_type`, perform the same validation, and currently also call `quantile(Dist(), p)` before subtracting the scaled standardized quantile.

## Dependencies

The header includes `fwd.hpp` for distribution declarations, `complement.hpp` for the complement wrapper types, policy and error-handling headers, `tools/traits.hpp` for distribution concept checks, and `fpclassify.hpp` for finite checks.

## Integration Points

This utility relies on a default-constructible standardized distribution `Dist()` and that distribution's `quantile` overload. It is part of the generic Boost.Math distribution layer rather than any one distribution. It integrates with the complement helper syntax so callers can express upper-tail inputs without changing the positional function signature.

## Risks

The scale check only requires finiteness, not positivity, even though a negative scale usually has no statistical meaning for the target distributions. The complement overloads validate a complement probability but use `quantile(Dist(), p)` rather than `quantile(complement(Dist(), p))`, so callers must verify expected upper-tail semantics against tests and Boost documentation. Boundary probabilities may delegate to distribution-specific overflow behavior. Because the function default-constructs `Dist`, it works only for distributions whose standardized default constructor is meaningful.

## Test/Build Signals

Build signals are template instantiation of the explicit, default-policy, `complemented3_type`, and `complemented4_type` overloads. Tests should use at least one known location-scale distribution, verify that plugging the returned location back into the target distribution reproduces the requested probability, and cover invalid probability, non-finite `z`, non-finite scale, and endpoint probabilities. No build or test command was run for this report.
