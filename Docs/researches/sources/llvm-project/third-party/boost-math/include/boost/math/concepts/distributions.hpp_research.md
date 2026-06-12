# Research: sources/llvm-project/third-party/boost-math/include/boost/math/concepts/distributions.hpp

## Purpose
Defines a Boost.Concept-style distribution concept and an archetype used to verify that Boost.Math distributions expose the required non-member APIs and selected distribution-specific members.

## Important APIs/Data Structures
`distribution_archetype<RealType>` models a copyable/assignable distribution with `value_type`. `DistributionConcept<Distribution>` checks `cdf`, `pdf`, `quantile`, complemented `cdf`/`quantile`, statistical accessors, `range`, `support`, and distribution-specific methods through overloaded `test_extra_members`.

## Control Flow
The `constraints()` method performs compile-time concept checks by forming calls and suppressing unused results. It repeats common accessors for `value_type`, `float`, `double`, optional `long double`, `int`, and `unsigned long` arguments, then dispatches `test_extra_members`.

## Dependencies
Unavailable in standalone mode. Depends on Boost distribution complement/fwd headers, Boost.ConceptCheck, `<utility>`, and many distribution forward declarations from `fwd.hpp`.

## Integration Points
Used by tests and template constraints to ensure distribution implementations follow the common Boost.Math API contract. It also codifies extra methods for specific distributions such as binomial, beta, chi-squared, and normal.

## Risks
This is compile-time verification only and uses dummy objects that must never be evaluated. The concept can become stale when distribution APIs change or when new distributions lack a `test_extra_members` specialization.

## Test/Build Signals
Successful compilation is the main signal. Standalone builds intentionally fail. Distribution test suites should instantiate `DistributionConcept` for each distribution and policy combination.
