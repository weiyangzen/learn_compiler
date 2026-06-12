# Research: sources/llvm-project/third-party/boost-math/include/boost/math/distributions/complement.hpp

## Purpose
This header defines lightweight wrapper types used to request complemented distribution operations such as `cdf(complement(dist, x))` and `quantile(complement(dist, q))`.

## Important APIs/Data Structures
- `complemented2_type` through `complemented7_type` store a distribution reference plus one to six parameter references.
- Overloaded `complement(...)` factory functions construct the corresponding wrapper.
- Assignment operators are deleted privately to keep wrappers lightweight and non-assignable.

## Control Flow
There is no algorithmic runtime flow beyond wrapper construction. Distribution headers provide overloads that pattern-match these wrapper types and compute complementary results with numerically stable formulas.

## Dependencies
The header includes only Boost config. It relies on downstream distribution headers to define overloads for the wrapper types.

## Integration Points
This is a central API convention across Boost.Math distributions. Headers such as beta, binomial, cauchy, chi-squared, exponential, and arcsine use `complemented2_type` overloads to avoid direct `1 - cdf` cancellation.

## Risks
The wrappers store references to the distribution and parameters, so temporaries must not outlive the expression in which the complement is consumed. Adding new complemented arities or changing reference semantics can affect many distribution overloads.

## Test/Build Signals
Tests should verify that `complement(dist, param...)` binds overloads without copies, works with const distributions and promoted argument types, and remains GPU-annotation compatible. Runtime behavior is tested through each distribution's complement overloads.
