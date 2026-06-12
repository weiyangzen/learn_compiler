# Research: sources/llvm-project/third-party/boost-math/include/boost/math/differentiation/autodiff_cpp11.hpp

## Purpose
This header supplies the C++11-compatible implementation pieces for Boost.Math forward-mode automatic differentiation. It is intentionally not a standalone public include; it is guarded by `BOOST_MATH_DIFFERENTIATION_AUTODIFF_HPP` and is meant to be included from `autodiff.hpp` after the primary `fvar` declarations are available.

## Important APIs/Data Structures
- `fvar<RealType, Order>` member definitions implement construction, coefficient application, derivative extraction, epsilon multiplication, root assignment, negation, and scalar multiplication for C++11.
- `detail::Curry<RootType, Func>` binds a leading derivative index and forwards remaining indices to a coefficient/derivative functor.
- `detail::product<T>(...)` multiplies factorial terms used by `fvar::derivative`.
- `make_ftuple<RealType, Orders...>(...)` builds tuples of `fvar` variables for multivariate autodiff inputs.

## Control Flow
Construction dispatches through `fvar_cpp11(std::true_type/std::false_type)` depending on whether `RealType` is itself an `fvar`. Recursive/nested autodiff stores an inner `fvar` in the root coefficient, while scalar roots store the value and a first derivative marker. `at()` similarly dispatches between direct coefficient access and nested access. Coefficient and derivative application walk orders using Horner-style accumulation or non-Horner epsilon products. Multiplication and negation use type-dispatch helpers to avoid invalid scalar operations on nested fvars.

## Dependencies
The implementation depends on declarations and aliases from `autodiff.hpp`, especially `fvar`, `root_type`, `is_fvar`, `promote`, `get_type_at`, `order_sum`, and `zero`. It includes `<type_traits>` and `boost/math/tools/mp.hpp` for C++11 metaprogramming utilities.

## Integration Points
This file is part of the `boost::math::differentiation::autodiff_v1` inline namespace and extends the public API declared elsewhere. It integrates with Boost.Math factorial utilities, tuple construction, and the recursive `fvar` representation used by multivariate derivatives. The comment at the top states changes should stay downstream from the C++17 `autodiff.cpp` implementation.

## Risks
The file relies on C++11 tag dispatch and template hacks to avoid eager compilation on older Visual Studio, so seemingly harmless refactors can instantiate invalid branches. Indexing uses `std::array::at` and can throw `std::out_of_range` for invalid derivative orders. Multiplication skips zero coefficients to avoid `0 * inf` becoming NaN; changing that behavior can alter edge-case semantics.

## Test/Build Signals
Build coverage should compile through `autodiff.hpp`, not by including this header directly. Useful tests include scalar and nested `fvar` construction, multivariate `make_ftuple`, derivative factorial scaling, Horner and non-Horner coefficient paths, and C++11 compiler compatibility.
