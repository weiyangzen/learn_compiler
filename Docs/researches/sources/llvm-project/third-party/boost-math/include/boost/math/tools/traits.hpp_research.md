# Research: sources/llvm-project/third-party/boost-math/include/boost/math/tools/traits.hpp

## Purpose
This header defines detection traits for Boost.Math distribution-like types and scaled distributions.

## Important APIs/data structures
- Detail macro `BOOST_MATH_HAS_NAMED_TRAIT` generates `has_value_type`, `has_policy_type`, and `has_backend_type`.
- `has_cdf` and `has_quantile` detect overload availability by comparing fallback overload sizes.
- `is_distribution<T>` is true when `cdf`, `quantile`, `value_type`, and `policy_type` are present.
- `is_scaled_distribution<T>` adds detection for `location()` and `scale()` member functions returning `value_type`.

## Control flow
All logic is compile-time SFINAE. Named-type traits test for nested typedefs. Function detection declares fallback `cdf` and `quantile` overloads returning `char`; if unqualified lookup finds a better overload, the size comparison changes. Scaled distribution detection only runs the member-function pointer tests after the base distribution test succeeds.

## Dependencies
Only `<type_traits>` is included. The implementation is in `boost::math::tools` with supporting traits in `boost::math::tools::detail`.

## Integration points
Generic distribution algorithms can use these traits to constrain overloads or choose behavior for scaled distributions. The unqualified `cdf` and `quantile` checks rely on Boost.Math distribution overloads being visible to lookup.

## Risks
The distribution test is intentionally heuristic and can produce false positives or false negatives. Detection can be sensitive to overload visibility, ADL, cv-qualification, and exact member signatures for `location` and `scale`. The `static D d;` pattern requires care with incomplete or non-default-friendly types, though it is unevaluated in the size checks.

## Test/build signals
Tests should cover standard Boost distributions, non-distribution types with partial APIs, scaled and unscaled distributions, types with overloaded or differently qualified `location`/`scale`, and variable-template helper availability under C++14+.
