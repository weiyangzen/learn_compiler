# Research: sources/llvm-project/third-party/boost-math/include/boost/math/special_functions/chebyshev.hpp

## Purpose
This header provides Chebyshev polynomial evaluation (`T_n`, `U_n`), `T_n` derivatives, the recurrence step helper, and Clenshaw recurrence utilities for Chebyshev series on canonical and finite intervals.

## Important APIs/Data Structures
- Public APIs: `chebyshev_next`, `chebyshev_t`, `chebyshev_u`, `chebyshev_t_prime`, and `chebyshev_clenshaw_recurrence`.
- Detail helpers: `expt` for integer exponentiation and `chebyshev_imp<Real, second>`.
- Interval Clenshaw uses `detail::unchecked_chebyshev_clenshaw_recurrence` with endpoint-aware modified recurrences.

## Control Flow
For `T_n`, values outside `[-1, 1]` use `cosh(n*acosh(|x|))` with sign adjustment for negative `x`. For `U_n`, values outside `[-1, 1]` use the closed form with powers of `x +/- sqrt(x*x - 1)`. Inside the interval both families use recurrence from `T0` and `T1`. `chebyshev_t_prime` returns zero for `n == 0` and otherwise computes `n * U_{n-1}`. Clenshaw recurrence handles length zero/one directly, validates interval bounds, and uses modified recurrences near interval endpoints to reduce error.

## Dependencies
Direct dependencies are `<cmath>`, `<type_traits>`, `math_fwd.hpp`, policy error handling, constants, promotion tools, and throw-exception tools. Older configurations include Boost's `acosh.hpp` instead of `std::acosh`.

## Integration Points
`chebyshev_transform.hpp` uses this header to evaluate fitted Chebyshev series and derivatives. The Clenshaw routines are public utilities for other approximation code.

## Risks
Unsigned reverse loops in Clenshaw must only execute when length checks guarantee safe bounds. Outside-interval formulas can overflow for large `n` or `|x|`. The macro selecting `std::acosh` versus Boost `acosh` affects dependencies and policy forwarding. Endpoint-modified Clenshaw paths are accuracy-sensitive.

## Test/Build Signals
Test signals include recurrence identity checks, known polynomial values, outside-domain values for both parity cases, derivative identity `T'_n = n U_{n-1}`, Clenshaw comparisons to direct sums, interval-bound exceptions, and builds in C++ modes with and without standard `acosh`.
