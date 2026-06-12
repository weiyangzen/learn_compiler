# Research: sources/llvm-project/third-party/boost-math/include/boost/math/special_functions/detail/bessel_kn.hpp

## Purpose
This header implements integer-order modified Bessel functions of the second kind, `K_n(x)`, using direct order-zero/order-one kernels plus forward recurrence for higher order.

## Important APIs/Data Structures
The main API is `boost::math::detail::bessel_kn(int n, T x, const Policy& pol)`. It uses recurrence variables `prev`, `current`, and `value`, plus `scale` to prevent overflow during recurrence. It calls `bessel_k0` and `bessel_k1` as seeds.

## Control Flow
The function first validates `x`: negative `x` raises a domain error, while `x == 0` raises overflow for `n == 0` or domain error for complex-infinity cases. Negative order is mapped to positive order because `K_{-n}(x) = K_n(x)`. Orders `0` and `1` call direct kernels. Higher orders use the recurrence `K_{k+1} = 2k*K_k/x + K_{k-1}`, with scaling when intermediate values approach `max_value<T>()`. A final overflow check applies before returning.

## Dependencies
It includes Boost config, precision, policy error handling, `bessel_k0.hpp`, `bessel_k1.hpp`, sign utilities, and numeric tools through included headers.

## Integration Points
This is the integer-order fast path for public modified Bessel `K`. It depends directly on the accuracy of `bessel_k0` and `bessel_k1` and shares policy behavior with higher-level special-function wrappers.

## Risks
Forward recurrence grows quickly for small `x` and high `n`, so scale handling and overflow checks are critical. Domain behavior differs between `x < 0`, `x == 0`, and positive `x`; wrappers must pass a policy consistent with user expectations.

## Test/Build Signals
Tests should cover negative `x`, zero `x`, negative order, `n == 0/1`, high order with small `x`, and overflow-policy behavior. Recurrence identity checks are useful for moderate orders.
