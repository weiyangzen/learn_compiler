# Research: sources/llvm-project/third-party/boost-math/include/boost/math/special_functions/detail/erf_inv.hpp

## Purpose

This header implements Boost.Math inverse error functions: `boost::math::erf_inv` and `boost::math::erfc_inv`. The main non-NVRTC implementation shares a detail routine that computes inverse `erf` from normalized `(p, q)` inputs, using rational approximations for up to 64 bits of precision and Halley iteration for wider precision types. Under `BOOST_MATH_HAS_NVRTC`, the header delegates to device/runtime functions such as `::erfinv`, `::erfinvf`, `::erfcinv`, and `::erfcinvf`.

## Important APIs and Data Structures

- `detail::erf_inv_imp<T, Policy>(p, q, pol, integral_constant<int, 64>)` implements the table-driven/rational approximation path for 80-bit long double and smaller, as described by the file comment.
- `detail::erf_inv_imp<T, Policy>(p, q, pol, integral_constant<int, 0>)` is the generic precision path. It first obtains a 64-bit-quality guess and then uses Halley iteration when `policies::digits<T, Policy>() > 64`.
- `detail::erf_roots<T, Policy>` is a functor returning value, first derivative, and second derivative as a `boost::math::tuple<T,T,T>` for `tools::halley_iterate`.
- `boost::math::erfc_inv(T z, const Policy& pol)` validates `z` in `[0, 2]`, normalizes to the shared `(p, q)` representation, dispatches by precision tag, and restores sign.
- `boost::math::erf_inv(T z, const Policy& pol)` validates `z` in `[-1, 1]`, normalizes by odd symmetry, dispatches by precision tag, and restores sign.
- Overloads without a policy forward to `policies::policy<>()`.

## Control Flow

The approximation implementation splits by input range:

1. For `p <= 0.5`, it uses a rational approximation of the form `p * (p + 10) * (Y + R(p))`.
2. For `p > 0.5` and `q >= 0.25`, it computes `sqrt(-2 * log(q)) / (Y + R(q - 0.25))`.
3. For `q < 0.25`, it computes `x = sqrt(-log(q))` and selects one of several tail approximations based on `x`: `< 3`, `< 6`, `< 18`, `< 44`, or the final far-tail branch. These use `x * (Y + R(x - B))`.

The public `erfc_inv` path handles special cases first: domain errors for values outside `[0, 2]`, positive overflow at `z == 0`, and negative overflow at `z == 2`. It then maps `z > 1` through the erfc reflection formula by setting `q = 2 - z`, `p = 1 - q`, and sign `-1`; otherwise it uses `p = 1 - z`, `q = z`, and sign `+1`.

The public `erf_inv` path similarly handles domain errors outside `[-1, 1]`, overflow at the endpoints, and exact zero. Negative inputs are normalized with `p = -z`, `q = 1 - p`, sign `-1`; nonnegative inputs use `p = z`, `q = 1 - z`, sign `+1`.

After normalization, both public functions choose a tag from `policies::precision<result_type, Policy>`: precision up to 64 bits uses the rational path, while higher or unknown precision uses the generic path. Results are evaluated in `policies::evaluation<result_type, Policy>::type`, then narrowed with `policies::checked_narrowing_cast`.

## Dependencies

- `<boost/math/tools/config.hpp>` supplies Boost.Math configuration, GPU annotations, constants, and macro utilities used by included Boost headers.
- `<type_traits>` supplies `std::integral_constant` and `std::remove_cv`.
- The implementation relies on Boost.Math facilities visible through existing includes/configuration: `tools::evaluate_polynomial`, `tools::halley_iterate`, `tools::max_value`, `tools::promote_args`, `BOOST_MATH_BIG_CONSTANT`, `BOOST_MATH_STATIC`, `BOOST_MATH_STATIC_LOCAL_VARIABLE`, `BOOST_MATH_STD_USING`, `constants::pi`, `boost::math::erf`, `boost::math::erfc`, `boost::math::tuple`, and policy helpers.
- Standard math functions are used through ADL-enabled names: `sqrt`, `log`, and `exp`.
- NVRTC mode depends on global device/runtime functions `::erfinv`, `::erfinvf`, `::erfcinv`, and `::erfcinvf`.

## Integration Points

This header is the implementation layer behind Boost.Math's inverse error-function API. It integrates with the policy system for domain handling, overflow behavior, precision selection, evaluation promotion, discrete quantile behavior, and iteration limits. It also integrates with GPU-capable builds through `BOOST_MATH_GPU_ENABLED` annotations and the NVRTC-specific delegation block.

The shared `(p, q)` convention is the key integration point between `erf_inv` and `erfc_inv`. Both public functions transform their input into the same normalized positive-domain problem, call `detail::erf_inv_imp`, and then apply a sign. That keeps coefficient tables and high-precision root refinement common to both APIs.

## Risks

- Endpoint and near-endpoint behavior is numerically sensitive because `q` can be very small and tail branches rely on `log(q)` and far-tail rational approximations.
- The generic high-precision path depends on the quality of the 64-bit initial guess and on Halley iteration convergence bounds. Incorrect policy iteration limits could produce policy errors or insufficient refinement.
- The non-NVRTC `erf_inv` function contains a duplicated `typedef typename policies::evaluation<result_type, Policy>::type eval_type;` in the same scope, which is harmless only if the compiler accepts identical typedef redeclarations.
- Public functions rely on `checked_narrowing_cast` after internal evaluation promotion; policy choices can therefore change whether narrowing issues are reported or ignored.
- NVRTC mode bypasses Boost's policy/domain machinery and delegates directly to external functions, so behavior may differ for invalid inputs, endpoints, precision, or error reporting.
- The rational coefficient arrays are hand/static data inside branches. Regression risk is high if coefficients, branch thresholds, or `Y` constants change without exhaustive numerical testing.

## Test and Build Signals

- Domain tests should cover `erf_inv` inputs below `-1`, above `1`, endpoints `-1` and `1`, and exact `0`; `erfc_inv` inputs below `0`, above `2`, endpoints `0` and `2`, and values around `1`.
- Numerical tests should cover every branch boundary: `p == 0.5`, `q == 0.25`, and tail `x` near `3`, `6`, `18`, and `44`.
- Symmetry/reflection tests should verify `erf_inv(-z) == -erf_inv(z)` and the corresponding sign behavior for `erfc_inv(z)` around `z == 1`.
- Precision tests should include float, double, long double, and any wider multiprecision configuration that triggers the Halley refinement path.
- Policy tests should exercise custom max root iterations, domain/overflow policies, internal promotion settings, and checked narrowing behavior.
- Build tests should include normal host compilation, GPU-enabled annotations, and NVRTC mode where the external inverse error functions are available.
