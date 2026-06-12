# Research: sources/llvm-project/third-party/boost-math/include/boost/math/tools/config.hpp

## Purpose
This is the central Boost.Math configuration header. It normalizes compiler, standard-library, platform, standalone, CUDA, SYCL, floating-point, threading, constexpr, polynomial-evaluation, and instrumentation feature macros used across the library.

## Important APIs/Data Structures
The exported surface is mostly macros: `BOOST_MATH_CXX14_CONSTEXPR`, `BOOST_MATH_IF_CONSTEXPR`, `BOOST_MATH_NOINLINE`, `BOOST_MATH_FORCEINLINE`, `BOOST_MATH_NOEXCEPT`, `BOOST_MATH_POLY_METHOD`, `BOOST_MATH_RATIONAL_METHOD`, `BOOST_MATH_MAX_POLY_ORDER`, `BOOST_MATH_GPU_ENABLED`, `BOOST_MATH_THREAD_LOCAL`, `BOOST_MATH_INLINE_CONSTEXPR`, FPU guard/instrumentation macros, and standard-using helper macros. Runtime helper APIs include `boost::math::tools::max` overloads for three and four values, `boost::math::suppress_unused_variable_warning`, `boost::math::detail::is_integer_for_rounding`, optional `detail::fpu_guard`, and GPU-safe swap/min/max functions.

## Control Flow
The header first excludes NVRTC from normal STL-heavy setup. It warns on pre-C++14 modes, then either maps Boost.Config features or synthesizes equivalent standalone macros. Platform sections disable or enable long-double math, C99 math, float128, native fpclassify, and workaround macros. Compiler sections choose polynomial/rational evaluation methods. Later sections define helper functions, FPU exception guards, instrumentation, thread-local behavior, constexpr table support, CUDA/SYCL annotations, GPU-safe operations, inline/static variable strategy, and a special NVRTC branch with minimal definitions.

## Dependencies
Normal builds use `boost/math/tools/is_standalone.hpp`, optionally `boost/config.hpp`, standard `<algorithm>`, `<limits>`, `<cmath>`, `<climits>`, `<cfloat>`, `<type_traits>`, optional `<cfenv>`, and CUDA/SYCL headers in GPU builds. It also includes `boost/math/tools/user.hpp` for user overrides.

## Integration Points
Nearly every Boost.Math header relies on this file for portable annotations, noexcept policy, polynomial dispatch, type support, GPU decoration, float128 enablement, and platform workarounds.

## Risks
Macro ordering is critical: user overrides must be set before inclusion, and changing defaults can alter ABI, overload sets, or numerical paths. Platform probes are compiler-version sensitive. The NVRTC branch intentionally avoids STL and can diverge from host semantics. The FPU guard is conditional and only protects affected platforms.

## Test/Build Signals
Signals are broad matrix builds: standalone and Boost.Config modes, C++14 through C++23, GCC/Clang/MSVC, CUDA, SYCL, NVRTC, no-exception, no-thread, float128, MinGW, and platforms with long-double quirks. Polynomial tests should verify selected method macros produce equivalent results.
