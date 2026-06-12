# Research: sources/llvm-project/third-party/boost-math/include/boost/math/common_factor.hpp

## Purpose
Acts as a deprecated Boost.Math forwarding header for common-factor facilities. It includes the compile-time and runtime common-factor wrappers unless Boost.Math is built in standalone mode.

## Important APIs/Data Structures
The header does not define functions directly. It includes `boost/math/common_factor_ct.hpp` and `boost/math/common_factor_rt.hpp`, which expose aliases to Boost.Integer gcd/lcm APIs.

## Control Flow
Preprocessor flow is the whole behavior: in non-standalone builds it includes the two subordinate headers and emits `BOOST_MATH_HEADER_DEPRECATED("<boost/integer/common_factor.hpp>")`; in standalone mode it errors.

## Dependencies
Depends on Boost.Integer through the subordinate headers and on `boost/math/tools/header_deprecated.hpp`.

## Integration Points
Provides backward-compatible include support for older code that included common-factor APIs through Boost.Math rather than Boost.Integer.

## Risks
This header is unavailable in standalone mode. Its deprecation macro can produce build warnings or errors depending on project warning policy.

## Test/Build Signals
Validation is compile-only: include this header in non-standalone mode and confirm the forwarded gcd/lcm symbols are reachable. Standalone configurations should expect the explicit `#error`.
