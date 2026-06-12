# Research: sources/llvm-project/third-party/boost-math/include/boost/math/special_functions/bessel_iterators.hpp

## Purpose
This header provides iterator-style recurrence helpers for Bessel sequences. The iterators expose adjacent Bessel values and advance by recurrence rather than repeated direct evaluation.

## Important APIs/Data Structures
- Detail recurrence functors: `bessel_jy_recurrence<T>` and `bessel_ik_recurrence<T>`.
- Public iterators: `bessel_j_backwards_iterator<T, Policy>`, `bessel_i_backwards_iterator<T, Policy>`, and `bessel_i_forwards_iterator<T, Policy>`.
- Each iterator stores a `boost::math::tools::function_recurrence_iterator` configured with initial adjacent values and a recurrence functor.

## Control Flow
The J backwards iterator initializes from `cyl_bessel_j(v, x)` and `cyl_bessel_j(v + 1, x)`, then advances toward lower order through the J/Y recurrence. The I backwards iterator initializes from `cyl_bessel_i(v, x)` and `cyl_bessel_i(v + 1, x)` but uses the I/K recurrence. The I forwards iterator initializes from `cyl_bessel_i(v, x)` and `cyl_bessel_i(v - 1, x)` and advances upward. Prefix and postfix increment forward to the recurrence iterator.

## Dependencies
Direct dependencies are `boost/math/tools/recurrence.hpp` and `bessel.hpp`. The iterator constructors depend on the Bessel public APIs in the same namespace and on policy forwarding.

## Integration Points
These iterators are convenience adapters over the Bessel APIs. They allow consumers to compute sequences of related orders without explicitly invoking recurrence utilities or manually managing the neighboring values.

## Risks
Recurrence stability depends on direction, order, and argument. Backward and forward recurrence are not equally stable for all Bessel families. The constructors do direct function evaluations, so all domain and policy behavior from `bessel.hpp` still applies. Advancing past meaningful orders is not guarded by these thin wrappers.

## Test/Build Signals
Test signals include iterator dereference before and after prefix/postfix increments, comparison with direct Bessel calls over short sequences, behavior for small `x`, non-integer `v`, and custom policies. Header-only build checks should include use in generic algorithms expecting iterator-like increment and dereference behavior.
