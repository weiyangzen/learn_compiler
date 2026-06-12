# Research: sources/llvm-project/third-party/boost-math/include/boost/math/special_functions/nonfinite_num_facets.hpp

## Purpose

This header defines locale facets for formatting and parsing floating-point infinities, NaNs, and signed zero in a controlled, C99-like way. It supports both modern spellings such as `inf`, `infinity`, and `nan(...)`, and optional legacy spellings.

## Important APIs/Data Structures

- Flag constants: `legacy`, `signed_zero`, `trap_infinity`, and `trap_nan`.
- `nonfinite_num_put<CharType, OutputIterator>` derives from `std::num_put` and overrides `do_put` for `double` and `long double`.
- `nonfinite_num_get<CharType, InputIterator>` derives from `std::num_get` and overrides `do_get` for `float`, `double`, and `long double`.
- Internal helpers handle fill/width adjustment, prefix/body emission, case conversion, string matching, sign parsing, and positive NaN creation.

## Control Flow

Output classifies the value with `boost::math::fpclassify`. Infinities and NaNs either throw `std::ios_base::failure` through `BOOST_MATH_THROW_EXCEPTION` when trap flags are active, or emit optional sign prefixes and `inf`/`nan` bodies honoring `showpos`, `uppercase`, width, fill, and adjustment flags. With `signed_zero`, negative zero is formatted as a negative version of the normal zero representation; finite non-zero values delegate to the base `std::num_put`.

Input first parses an optional sign and rejects repeated signs. It then inspects the next lowercased character. `i` routes to `inf`/`infinity`, `n` routes to `nan`, optional quiet/signaling suffixes, or `nan(...)` payload syntax, and `q`/`s` are accepted only in legacy mode as `qnan`/`snan` forms. Normal numbers delegate to `std::num_get`; in legacy mode, a parsed `1` followed by `#` can consume MS-style `1.#INF`, `1.#IND`, `1.#QNAN`, and `1.#SNAN` patterns.

## Dependencies

The header includes `<cstring>`, `<ios>`, `<limits>`, `<locale>`, Boost exception throwing, `fpclassify.hpp`, and `sign.hpp`. It depends on standard locale facets `std::num_put`, `std::num_get`, `std::ctype`, stream state flags, numeric limits, and Boost sign helpers.

## Integration Points

Users install these facets into a C++ locale and imbue streams to control non-finite I/O. The implementation is self-contained within `boost::math` and does not rely on `math_fwd.hpp`. It complements Boost.Math floating-classification functions by making non-finite textual interchange portable across standard library implementations.

## Risks

Parsing accepts or rejects strings based on flags and numeric_limits capabilities, so behavior differs by type and platform. Legacy parsing is intentionally broad and can surprise callers that expect strict C99 forms. The output facet manually manages stream width and fill, which is easy to regress. Trap flags use stream exceptions/fail bits rather than Boost.Math policy types.

## Test/Build Signals

Tests should cover formatting `inf`, `-inf`, `nan`, `-nan`, signed negative zero, `showpos`, `uppercase`, width/fill/internal/left/right adjustment, and trap flags. Parsing tests should cover accepted modern forms, legacy forms, payload forms, repeated signs, disabled legacy mode, disabled infinity/NaN support by type, and fail/eof state behavior.
