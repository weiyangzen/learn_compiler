# Research: sources/llvm-project/third-party/boost-math/include/boost/math/common_factor_rt.hpp

## Purpose
Provides deprecated Boost.Math namespace aliases for Boost.Integer runtime common-factor utilities.

## Important APIs/Data Structures
Exposes `gcd`, `lcm`, `gcd_range`, `lcm_range`, `gcd_evaluator`, and `lcm_evaluator` into `boost::math` via using declarations.

## Control Flow
The header only performs preprocessor and namespace forwarding. Non-standalone builds include Boost.Integer runtime common-factor support and emit a deprecation notice; standalone builds fail.

## Dependencies
Depends on `boost/integer/common_factor_rt.hpp` and `boost/math/tools/header_deprecated.hpp`.

## Integration Points
Supports legacy source includes while steering users to Boost.Integer.

## Risks
Behavior changes follow Boost.Integer, not this header. Deprecation diagnostics may be promoted to build failures in warning-as-error configurations.

## Test/Build Signals
Compile tests should call `boost::math::gcd` and `boost::math::lcm`, plus range helpers if available. Standalone mode should produce the intentional `#error`.
