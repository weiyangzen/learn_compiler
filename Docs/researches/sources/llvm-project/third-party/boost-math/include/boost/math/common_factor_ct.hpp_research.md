# Research: sources/llvm-project/third-party/boost-math/include/boost/math/common_factor_ct.hpp

## Purpose
Provides deprecated Boost.Math namespace aliases for Boost.Integer compile-time common-factor utilities.

## Important APIs/Data Structures
Exposes `boost::math::static_gcd`, `boost::math::static_lcm`, and `boost::math::static_gcd_type` as using declarations for the corresponding `boost::integer` templates.

## Control Flow
In non-standalone mode it includes Boost.Integer's compile-time common-factor header, emits a deprecation notice, and opens `boost::math` for aliases. In standalone mode it fails with `#error`.

## Dependencies
Depends on `boost/integer/common_factor_ct.hpp` and `boost/math/tools/header_deprecated.hpp`.

## Integration Points
Maintains source compatibility for users who previously reached compile-time gcd/lcm through Boost.Math.

## Risks
No independent implementation exists here; behavior and compatibility are wholly inherited from Boost.Integer. Deprecation warnings can affect strict builds.

## Test/Build Signals
Compile tests should instantiate `static_gcd` and `static_lcm` through `boost::math`. Standalone mode should be tested for the expected hard failure.
