# Research: sources/llvm-project/third-party/boost-math/include/boost/math/policies/policy.hpp

## Purpose

This header defines Boost.Math's compile-time policy system. Policies describe error behavior, precision, type promotion, discrete quantile rounding, undefined-property assertions, and iteration limits. Other Boost.Math headers consume these policy types to specialize behavior without runtime state.

## Important APIs/Data Structures

- Default policy macros such as `BOOST_MATH_DOMAIN_ERROR_POLICY`, `BOOST_MATH_PROMOTE_DOUBLE_POLICY`, and `BOOST_MATH_MAX_SERIES_ITERATION_POLICY` establish build-wide defaults when users do not define them.
- `error_policy_type` enumerates `throw_on_error`, `errno_on_error`, `ignore_error`, and `user_error`.
- Policy tag templates include `domain_error`, `pole_error`, `overflow_error`, `underflow_error`, `denorm_error`, `evaluation_error`, `rounding_error`, `indeterminate_result_error`, `promote_float`, `promote_double`, `assert_undefined`, `discrete_quantile`, `digits10`, `digits2`, `max_series_iterations`, and `max_root_iterations`.
- `policy<A1...A13>` accepts unordered policy arguments, validates them, and exposes normalized typedefs such as `domain_error_type`, `precision_type`, `promote_float_type`, and `max_root_iterations_type`.
- `normalise<Policy, A...>` merges overrides into an existing policy and removes default entries to reduce type size.
- `make_policy(...)` constructs normalized policy types from zero to eleven policy arguments.
- Helper traits include `evaluation<Real, Policy>`, `precision<Real, Policy>`, `digits`, `digits_base10`, `get_epsilon`, `get_max_series_iterations`, `get_max_root_iterations`, `is_policy`, `constructor_error_check`, `method_error_check`, and `is_noexcept_error_policy`.

## Control Flow

Most behavior is compile-time type selection. The file first establishes default macros, with GPU support and no-exception builds overriding some defaults toward non-throwing behavior. Macro helpers generate integral or boolean policy tag classes plus validity/default-detection traits.

`policy<A...>` validates every template argument with `is_valid_policy`, builds a meta-programming list of arguments, and finds the first argument matching each policy category. Missing categories fall back to their default tag. Precision is derived from `digits10` and `digits2`, preferring explicit bit precision when it is stronger.

Specializations reduce compile-time cost for all-default policies and forwarding policies. `normalise` repeats the category-selection process against an existing policy, removes default entries, pads the type list with `default_policy`, and produces a compact `policy` type. The `make_policy` overloads expose that normalization as constexpr construction helpers.

The bottom half computes dependent traits. `evaluation` promotes `float` to `double` and `double` to `long double` when policy says so. `precision` chooses usable bit precision for a real type and policy. `digits`, `digits_base10`, and `get_epsilon` turn policy precision into numeric values. Iteration helpers return policy limits. `is_noexcept_error_policy` inspects all error policy tags and reports whether none can throw or dispatch user code.

## Dependencies

The header depends on Boost.Math config, meta-programming utilities, numeric limits, type traits, and fixed-width integer helpers. It forward-declares `boost::math::tools::digits` and `epsilon`, which are used by precision and epsilon helpers. It also aliases `boost::math::tools::meta_programming` as `mp` for list search, indexing, removal, and push-back operations.

## Integration Points

All Boost.Math code that accepts a policy object can use `policy<>` for defaults or `make_policy` to build customized behavior. Error-handling code consumes the exposed `*_error_type` typedefs. Numeric algorithms consume `precision`, `digits`, `get_epsilon`, and iteration-limit helpers. Distribution constructors and member functions use `constructor_error_check` and `method_error_check` to decide whether to validate eagerly or let methods handle invalid states. The forwarding specializations support internal calls that disable promotion while preserving other default policy behavior.

## Risks

- The policy type is entirely template-driven; invalid arguments fail through static assertions that can produce large compiler diagnostics.
- Defaults vary by build macros. GPU support and `BOOST_MATH_NO_EXCEPTIONS` change error policies and promotion behavior, so the same source can instantiate different behavior across targets.
- `make_policy` overloads only cover up to eleven explicit arguments even though `policy` and `normalise` have more template slots.
- Category selection uses the first matching type from the argument list; duplicate policy categories are not explicitly rejected here, so later duplicates are ignored.
- Precision handling assumes radix-2 numeric limits for specialized real types, with static assertions guarding unsupported combinations.
- Some compile-time specializations list fewer template parameters than the primary `policy` declaration, so changes to policy arity require careful updates to keep the optimized cases aligned.

## Test/Build Signals

Build tests should instantiate default, customized, normalized, and forwarding policies across supported compiler modes. Compile-time assertions should cover each generated `is_*` trait, default detection, duplicate-category behavior, promotion traits, precision selection from `digits10` and `digits2`, and max-iteration accessors. Configuration tests should build with default macros, `BOOST_MATH_NO_EXCEPTIONS`, GPU-support macros, long-double-disabled macros, and `BOOST_MATH_USE_FLOAT128` when available to verify the intended typedefs and constants.
