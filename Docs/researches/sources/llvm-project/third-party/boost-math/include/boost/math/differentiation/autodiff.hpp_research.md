# Research: sources/llvm-project/third-party/boost-math/include/boost/math/differentiation/autodiff.hpp

## Purpose

This header implements Boost.Math Automatic Differentiation v1 using forward-mode Taylor coefficient variables. It provides a nested `fvar<RealType, Order>` type, construction helpers for single and multivariate automatic differentiation, overloaded arithmetic/comparison operators, many math-function overloads, and integration with Boost.Math promotion, policies, and numeric limits.

## Important APIs and Data Structures

- `boost::math::differentiation::detail::fvar<RealType, Order>` stores coefficients in `std::array<RealType, Order + 1> v`; `v[0]` is the root value and later elements are derivative coefficients.
- `root_type` recursively extracts the underlying scalar type from nested `fvar` instances.
- Trait helpers include `is_fvar`, `nest_fvar`, `get_depth`, `get_order_sum`, `get_root_type`, and `get_type_at`.
- Public aliases and factories:
  - `autodiff_fvar<RealType, Order, Orders...>` builds nested `fvar` types for multivariate derivatives.
  - `make_fvar<RealType, Order, Orders...>(value)` initializes a variable with first derivative coefficient set.
  - `make_ftuple<RealType, Orders...>(values...)` constructs a tuple of variables for multivariate functions when C++17 `if constexpr` support is available.
- `fvar` exposes arithmetic operators, comparisons against fvars/scalars, `at`, `derivative`, `operator[]`, `inverse`, `set_root`, explicit scalar conversions, and coefficient/derivative application helpers.
- Math overloads include `fabs`, `ceil`, `floor`, `exp`, `pow`, `sqrt`, `log`, `frexp`, `ldexp`, `sin`, `cos`, `tan`, inverse trig, `atan2`, `fmod`, round/trunc functions, hyperbolic functions, `digamma`, `erf`, `erfc`, `lambert_w0`, `lgamma`, `sinc`, and `tgamma`.

## Control Flow

Construction either creates a constant with only `v[0]` populated or creates a variable by setting the first derivative coefficient to one at the root level. Nested `fvar` types represent multivariate derivatives by recursively storing arrays inside arrays.

Arithmetic uses Taylor-series coefficient algebra. Addition and subtraction combine corresponding coefficients. Multiplication uses convolution via `std::inner_product`. Division computes coefficients recursively from the denominator root and higher-order denominator terms. Comparisons intentionally inspect only the root value.

Function composition is centralized through `apply_coefficients`, `apply_coefficients_nonhorner`, `apply_derivatives`, and `apply_derivatives_nonhorner`. These helpers split a value into root plus epsilon terms and rebuild the Taylor expansion with Horner or non-Horner evaluation. Individual math overloads compute scalar derivatives or coefficient generators, then delegate to those helpers. Special branches handle singularities or near-zero roots where Horner evaluation can produce worse infinity/NaN behavior.

At the bottom, the header specializes `std::numeric_limits` for `fvar` by inheriting from the root scalar limits, then integrates with Boost.Math `promote_args`, `real_cast`, and policy evaluation so generic Boost.Math algorithms can promote and evaluate fvar values consistently.

## Dependencies

- Includes `boost/cstdfloat.hpp`, Boost constants, Boost special functions (`trunc`, `round`, `acosh`, `asinh`, `atanh`, `digamma`, `polygamma`, `erf`, `lambert_w`), Boost config, and Boost promotion.
- Standard dependencies include `<algorithm>`, `<array>`, `<cmath>`, `<functional>`, `<limits>`, `<numeric>`, `<ostream>`, `<tuple>`, and `<type_traits>`.
- Falls back to `"autodiff_cpp11.hpp"` when `BOOST_MATH_NO_CXX17_IF_CONSTEXPR` is defined.

## Integration Points

The public namespace is `boost::math::differentiation::autodiff_v1`, exposed through an inline namespace. Users call standard-looking math functions by ADL or Boost namespace lookup on `fvar` values and retrieve derivatives with `derivative(...)`. Boost.Math internals use the numeric-limits specialization, promotion specializations, policy evaluation specializations, and `real_cast` integration to treat `fvar` as a real-number-like type.

## Risks

- Template complexity is high; small changes to promotion, nested depth, or order logic can produce difficult compile errors.
- Some operators assume coefficient arrays are compatible. For example, subtraction assignment iterates to `Order` and reads `cr.v[i]`, so mixed-order use should be reviewed carefully against friend access and expected instantiations.
- Comparisons ignore derivatives and compare only root values, which is mathematically intentional but can surprise code expecting structural equality.
- Singularities and branch cuts (`log(0)`, `sqrt(0)`, inverse trig boundaries, gamma reflection, Lambert W) require carefully chosen Horner/non-Horner paths to preserve useful infinities/NaNs.
- Stack arrays sized by `order_sum + 1` can become large for high-order or deeply nested derivatives.
- `make_ftuple` and several multivariate helpers are gated by C++17 `if constexpr`; C++11 compatibility depends on the included fallback header.

## Test and Build Signals

Compile tests should instantiate scalar and nested `autodiff_fvar` values across C++17 and C++11 fallback configurations. Runtime tests should verify first and higher derivatives for polynomials, products, quotients, compositions, multivariate `atan2`/`pow`, and representative special functions against analytic formulas or finite-difference checks. Edge tests should cover zero roots, infinities, NaNs, branch boundaries, high order values, `numeric_limits`, stream output, Boost promotion, and policy evaluation.
