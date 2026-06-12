# Research: sources/llvm-project/third-party/boost-math/include/boost/math/distributions/holtsmark.hpp

## Purpose

This header implements Boost.Math's Holtsmark distribution, a symmetric heavy-tailed stable distribution with location and scale parameters. It provides PDF, CDF, quantile, complemented operations, entropy, and selected summary statistics using precomputed rational approximations for supported floating-point precisions.

## Important APIs/Data Structures

- `holtsmark_distribution<RealType, Policy>` stores `mu` as location and `c` as scale.
- `typedef holtsmark_distribution<double> holtsmark` is the double-precision alias.
- Accessors are `location()` and `scale()`.
- Detail functions include precision-specific `holtsmark_pdf_plus_imp_prec`, `holtsmark_pdf_imp_prec`, `holtsmark_cdf_plus_imp_prec`, `holtsmark_cdf_imp_prec`, `holtsmark_quantile_upper_imp_prec`, `holtsmark_quantile_imp_prec`, and `holtsmark_entropy_imp_prec`.
- Public functions include `range`, `support`, `pdf`, `cdf`, `quantile`, complemented `cdf` and `quantile`, `mean`, `variance`, `mode`, `median`, `skewness`, `kurtosis`, `kurtosis_excess`, and `entropy`.

## Control Flow

Construction validates finite location and positive scale through common distribution checks. Public PDF/CDF/quantile functions forward into detail implementations, where location, scale, `x`, or probability are validated again.

For PDF and CDF, the detail path standardizes `u = (x - location) / scale`, selects a precision tag based on `policies::precision` after type promotion, and dispatches to approximation code for 53-bit or 113-bit mantissas. PDF divides the standardized density by scale. CDF passes a complement flag so the same implementation can handle lower and upper tails. Quantile validates probability, selects the same precision tag, computes the standardized quantile, then returns `location + scale * standardized_value`.

Summary statistics reflect the distribution's heavy-tailed behavior: mean, mode, and median are the location; variance is infinity; skewness and kurtosis are undefined and intentionally trigger `assert_undefined` static assertions plus policy domain errors. Entropy is delegated to a precision-specific detail implementation.

## Dependencies

The header depends on Boost.Math config, numeric limits, tuple and type traits, constants, complement support, common error handling, derived accessors, rational approximation tools, `cbrt`, policy/error handling, promotion tools, `fwd.hpp`, big constants, and standard math/utility headers.

## Integration Points

The implementation is integrated with Boost.Math's distribution API and complement framework. It uses `derived_accessors.hpp` early because some accessors may depend on generic distribution behavior, but the file also defines custom accessors afterward. Its approximation tables are self-contained inside the header and are selected through Boost.Math policy precision machinery.

## Risks

Only known precisions up to 113 mantissa bits are supported; unsupported types fail a static assertion. The approximation-heavy implementation has many branch thresholds and coefficient tables, so regression tests need broad coverage over the center, shoulders, and extreme tails. Undefined moment functions intentionally fail under policies that assert undefined behavior. Heavy tails mean variance is infinite and quantile endpoints can be numerically extreme. The file is large enough that local edits risk damaging coefficient tables or threshold logic.

## Test/Build Signals

Build tests should instantiate 53-bit and, when available, 113-bit real types. Runtime tests should compare PDF/CDF/quantile against reference values across negative and positive standardized inputs, verify symmetry, check complemented tail accuracy, validate location-scale transformation, confirm variance infinity and undefined skewness/kurtosis behavior, and exercise entropy. No build or test command was run for this report.
