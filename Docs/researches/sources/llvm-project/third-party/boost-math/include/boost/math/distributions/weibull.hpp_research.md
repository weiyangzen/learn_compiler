# Research: sources/llvm-project/third-party/boost-math/include/boost/math/distributions/weibull.hpp

## Purpose
Defines Boost.Math's Weibull probability distribution template, including parameter validation, density, distribution, quantile, complement, and descriptive-statistic functions for generic real types and policies.

## Important APIs/Data Structures
`weibull_distribution<RealType, Policy>` stores `shape()` and `scale()`; the `weibull` alias selects `double`. Free APIs include `pdf`, `logpdf`, `cdf`, `logcdf`, `quantile`, complement overloads, `range`, `support`, `mean`, `variance`, `mode`, `median`, `skewness`, `kurtosis_excess`, `kurtosis`, and `entropy`. Internal helpers `check_weibull_shape`, `check_weibull_x`, and `check_weibull` mediate policy-aware error handling.

## Control Flow
Construction validates positive finite shape and scale. Evaluation paths first validate arguments through common distribution error handlers, then compute normalized `x / scale` powers. CDF/log-CDF use `expm1`/`log1p` style functions for small-probability stability, quantile inverts the CDF with logarithmic complement handling, and moments reuse gamma-function calls at shape-dependent offsets.

## Dependencies
Includes Boost.Math config/numeric-limit/type-trait support, distribution forward declarations, gamma, `log1p`, `expm1`, common distribution error handling, complement support, and derived accessors. Direct include scan for this 488-line file: `#include <boost/math/tools/config.hpp>`, `#include <boost/math/tools/numeric_limits.hpp>`, `#include <boost/math/tools/type_traits.hpp>`, `#include <boost/math/tools/cstdint.hpp>`, `#include <boost/math/distributions/fwd.hpp>`, `#include <boost/math/special_functions/gamma.hpp>`, `#include <boost/math/special_functions/log1p.hpp>`, `#include <boost/math/special_functions/expm1.hpp>`, `#include <boost/math/distributions/detail/common_error_handling.hpp>`, `#include <boost/math/distributions/complement.hpp>`, `#include <boost/math/distributions/detail/derived_accessors.hpp>`

## Integration Points
Acts as the public Weibull distribution endpoint consumed by Boost.Math distribution clients and by `boost/math/distributions/fwd.hpp` declarations. Policy and complement types connect it to the wider distribution framework, including generic accessors added by `derived_accessors.hpp`.

## Risks
Numerical risk centers on overflow/underflow in `pow(x / scale, shape)` and moment gamma calls for extreme shape values. API behavior depends heavily on policies for domain errors, and mode has a boundary case when shape is not greater than one.

## Test/Build Signals
A useful build signal is header-only compilation with several `RealType`/`Policy` combinations. Tests should compare PDF/CDF/quantile inverse relationships, complement branches, logarithmic forms near zero and one, and moment formulas for known shape/scale values.
