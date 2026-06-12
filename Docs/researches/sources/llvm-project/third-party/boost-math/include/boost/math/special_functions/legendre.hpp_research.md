# Research: sources/llvm-project/third-party/boost-math/include/boost/math/special_functions/legendre.hpp

## Purpose

This header implements Legendre polynomials and related operations for Boost.Math. It provides first-kind `P_l(x)`, second-kind `Q_l(x)`, derivatives of `P_l(x)`, zeros of `P_l(x)`, and associated Legendre polynomials `P_l^m(x)`, all with Boost.Math policy-based error handling and type promotion.

## Important APIs and Data Structures

- `legendre_next(l, x, Pl, Plm1)` computes the recurrence step for ordinary Legendre P/Q polynomials.
- `detail::legendre_imp(l, x, pol, second)` evaluates ordinary P or Q values by recurrence, depending on `second`.
- `detail::legendre_p_prime_imp(l, x, pol, Pn*)` evaluates `P_l'(x)` and can optionally return `P_l(x)` at the same point.
- `detail::legendre_p_zero_func<T, Policy>` adapts `P_n(x)` and `P_n'(x)` to the pair-returning Newton functor interface.
- `detail::legendre_p_zeros_imp<T>(n, pol)` computes the nonnegative zeros returned by the public zeros API.
- Public APIs include `legendre_p(l, x)`, `legendre_p(l, x, pol)`, `legendre_p_prime(l, x)`, `legendre_p_prime(l, x, pol)`, `legendre_p_zeros<T>(l)`, `legendre_p_zeros<T>(l, pol)`, `legendre_q(l, x)`, `legendre_q(l, x, pol)`, and associated-polynomial overloads `legendre_p(l, m, x)`.
- `legendre_next(l, m, x, Pl, Plm1)` provides the recurrence step for associated Legendre polynomials.

## Control Flow

Ordinary P/Q evaluation first checks that `x` is in `[-1, 1]`. For P, it seeds `p0 = 1` and `p1 = x`; for Q, it seeds `p0 = (log1p(x) - log1p(-x)) / 2` and `p1 = x * p0 - 1`. It returns the seed for order zero, otherwise iterates the three-term recurrence until the requested order is reached.

`legendre_p_prime_imp` checks the same domain, handles `l == 0`, and then builds the derivative through a parity-based sum of lower-order Legendre polynomials. When a `Pn` output pointer is supplied, it advances the recurrence one more step so root finding can obtain both the value and derivative from one traversal.

`legendre_p_zeros_imp` returns an empty vector for `n == 0`, stores only the zero and positive roots, and uses symmetry implicitly. Odd orders reserve an initial zero at index 0. For each remaining root, it constructs Szego bounds, uses a Tricomi-based initial estimate, and calls `tools::newton_raphson_iterate` with a `legendre_p_zero_func`. It raises an evaluation error when the policy iteration limit is exhausted.

Associated `legendre_p(l, m, x)` checks the domain, maps negative degree `l` to `-l - 1`, handles special cases such as `(l == 0 && m == -1)`, converts negative orders with a gamma-ratio factor and sign, returns zero for `m > l`, delegates `m == 0` to the ordinary polynomial, and otherwise seeds `P_m^m` with `double_factorial(2m - 1) * (1 - x*x)^(m/2)` before recurring upward.

## Dependencies

The header depends on standard utility/vector/type-traits support plus Boost.Math forward declarations, factorial helpers, root finding, configuration, and C++03 compatibility warnings. It also uses policy validation and narrowing, `boost::math::log1p`, `boost::math::tgamma`, `boost::math::tgamma_ratio`, `boost::math::double_factorial`, Boost constants, numeric limits, and Newton iteration helpers.

Template return types rely on `tools::promote_args`, while policy-aware wrappers use `policies::evaluation`, `policies::checked_narrowing_cast`, `policies::raise_domain_error`, `policies::raise_evaluation_error`, `policies::digits`, and `policies::get_max_root_iterations`.

## Integration Points

The declarations are mirrored in `special_functions/math_fwd.hpp`, so this header supplies the implementations for Boost.Math's public Legendre API. `quadrature/gauss.hpp` uses `legendre_p_zeros` and `legendre_p_prime` to construct Gauss-Legendre abscissas and weights. `quadrature/gauss_kronrod.hpp` combines Legendre zeros and derivatives with Legendre-Stieltjes zeros for Kronrod rules.

`special_functions/legendre_stieltjes.hpp` depends on `legendre_p` and `legendre_p_zeros` while building Stieltjes polynomial support. Generic callers interact through free functions, with policy overloads controlling domain, narrowing, and root-iteration behavior.

## Risks

The ordinary domain check permits endpoints for all P and Q paths, but `legendre_q` evaluates logarithms of `1 - x` and `1 + x`; endpoint behavior can therefore produce infinities or policy-dependent floating behavior rather than a separate endpoint diagnostic.

Derivative evaluation uses a specialized parity sum instead of the common closed form involving division by `x*x - 1`. This avoids endpoint singular division but makes correctness dependent on parity toggling and recurrence alignment.

`legendre_p_zeros_imp` returns only half the roots plus zero for odd order, matching Boost's quadrature table needs. Callers expecting all roots must mirror the returned values themselves.

Associated polynomial edge cases are delicate for negative `m`, negative `l`, `m > l`, and endpoints where `(1 - x*x)^(abs(m)/2)` may underflow or hit zero. The negative-order gamma-ratio path depends on policy behavior and accurate `tgamma_ratio` support.

## Test and Build Signals

Tests should cover low-order known values, recurrence consistency through `legendre_next`, derivative checks against finite differences or known formulas, `P_l(-x)` parity, and `legendre_q` behavior near and at `x = +/-1` under the active policy.

Zeros tests should verify vector size, ordering, symmetry expectations, residual `P_n(x) ~= 0`, Newton iteration-limit behavior, and use in Gauss-Legendre weight formulas. Associated-polynomial tests should cover positive and negative `m`, negative `l`, `m > l`, endpoints, and comparison against known small-degree values.

Build signals include standalone inclusion, template instantiation for `float`, `double`, `long double`, and policy-customized calls, plus successful compilation of dependent quadrature headers that use `std::vector<T>` zeros and derivative values.
