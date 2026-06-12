# Research: sources/llvm-project/third-party/boost-math/include/boost/math/ccmath/detail/config.hpp

## Purpose
This detail header centralizes feature gating for `ccmath`, deciding whether the constexpr math headers are usable on the current compiler/library configuration.

## Important APIs/Data Structures
The key output is the macro `BOOST_MATH_NO_CCMATH`. It includes standard math/type/limits headers plus Boost tools for constant-evaluation and standalone detection.

## Control Flow
In non-standalone Boost builds, it includes `boost/config.hpp` and disables ccmath when `BOOST_MATH_NO_CXX17_IF_CONSTEXPR` is present. In standalone mode, it checks `_MSVC_LANG` or `__cplusplus` for at least C++17. For non-MSVC standard libraries, it also checks `__cpp_lib_bool_constant`.

## Dependencies
It depends on `<cmath>`, `<type_traits>`, `<limits>`, `boost/math/tools/is_constant_evaluated.hpp`, `boost/math/tools/is_standalone.hpp`, and optionally `boost/config.hpp`.

## Integration Points
Every individual `ccmath` header includes this file and emits a local `#error` when `BOOST_MATH_NO_CCMATH` is defined.

## Risks
Macro detection can be conservative or stale for unusual compilers. Standalone and non-standalone paths make different assumptions about Boost.Config availability.

## Test/Build Signals
Signals include compiling ccmath headers under C++17 and later, expected failure under older standards, and standalone/non-standalone configuration coverage.
