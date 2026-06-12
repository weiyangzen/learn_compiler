# Research: sources/llvm-project/third-party/boost-math/include/boost/math/tools/convert_from_string.hpp

## Purpose
This header converts string literals or C strings into target numeric or string-like types while preserving direct `const char*` construction when possible.

## Important APIs/Data Structures
`convert_from_string_result<T>::type` resolves to `const char*` when `T` is constructible from `const char*`, otherwise `T`. `convert_from_string<Real>(const char*)` dispatches to overloads selected by `std::is_constructible<Real, const char*>`.

## Control Flow
For types constructible from `const char*`, the function returns the input pointer directly and is `constexpr noexcept`. Otherwise it uses Boost lexical cast unless standalone mode disables it. In C++23/GCC float128-related configurations where `BOOST_MATH_USE_CHARCONV_FOR_CONVERSION` is set, arithmetic targets use `std::from_chars`; non-arithmetic targets still use lexical cast.

## Dependencies
The file includes `config.hpp` and `<type_traits>`. Non-standalone builds include `boost/lexical_cast.hpp`, temporarily undefining macro `I` on MSVC/GCC to avoid conflicts. The charconv path depends on headers brought in by `config.hpp`.

## Integration Points
Boost.Math constants, tests, and table parsers can use this helper to materialize numeric values from literal strings while allowing string-like policy types to retain C-string inputs.

## Risks
Standalone mode without lexical cast intentionally triggers a static assertion for unsupported conversions. The `from_chars` branch does not inspect the returned error code, so malformed strings would silently return a default/partially parsed value. The conditional noexcept only reflects C-string constructibility.

## Test/Build Signals
Tests should cover arithmetic targets, `const char*`, `std::string`, multiprecision/non-arithmetic types through lexical cast, standalone failure expectations, malformed input, and charconv-enabled GCC/C++23 configurations.
