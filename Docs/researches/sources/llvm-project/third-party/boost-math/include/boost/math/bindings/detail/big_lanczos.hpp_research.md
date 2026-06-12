# Research: sources/llvm-project/third-party/boost-math/include/boost/math/bindings/detail/big_lanczos.hpp

## Purpose
This detail header supplies high-precision Lanczos coefficient sets for gamma-family special functions used by arbitrary-precision bindings.

## Important APIs/Data Structures
It defines `lanczos13UDT` as an alias to the standard `lanczos13`, plus `lanczos22UDT`, `lanczos31UDT`, and `lanczos61UDT`. These structs provide static functions such as `lanczos_sum`, `lanczos_sum_expG_scaled`, `lanczos_sum_near_1`, `lanczos_sum_near_2`, and `g()`. Coefficients are stored as static arrays built from `BOOST_MATH_BIG_CONSTANT` or `BOOST_MATH_HUGE_CONSTANT`.

## Control Flow
Each Lanczos struct forces coefficient initialization with `lanczos_initializer<..., T>::force_instantiate()`, then evaluates rational or coefficient sums for the input type. Higher-numbered variants are intended for higher precision, culminating in `lanczos61UDT` for roughly 100 decimal digit work.

## Dependencies
It depends directly on `boost/math/special_functions/lanczos.hpp` and indirectly on Boost.Math rational evaluation and big-constant machinery through the included Lanczos infrastructure.

## Integration Points
The MPFR, mpreal, and NTL binding headers choose among these coefficient sets based on current precision and specialize `boost::math::lanczos::lanczos<T, Policy>`.

## Risks
Large coefficient tables are compile-time and maintenance-heavy. Selecting too small a coefficient set for the active precision reduces accuracy, while selecting too large can cost performance. The constants assume compatible arbitrary-precision construction from decimal literals.

## Test/Build Signals
Signals are successful template instantiation for binding types and high-precision gamma/lgamma/beta tests across precision thresholds around 72, 120, 170, and higher-bit operation.
