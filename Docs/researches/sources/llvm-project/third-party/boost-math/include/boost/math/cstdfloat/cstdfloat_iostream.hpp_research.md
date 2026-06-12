# Research: sources/llvm-project/third-party/boost-math/include/boost/math/cstdfloat/cstdfloat_iostream.hpp

## Purpose

This header implements stream insertion and extraction for Boost's internal 128-bit floating type. On GNU/libquadmath it delegates formatting and parsing to `quadmath_snprintf` and `strtoflt128`; on Intel or test-emulated Intel paths it synthesizes decimal formatting/parsing in C++ because native iostream support is unavailable.

## Important APIs and Data Structures

- `boost::math::detail::read_string_while(std::istream&, std::string const&)` consumes a maximal run of permitted numeric characters and sets stream state bits.
- GNU path:
  - `std::operator<<` for `float_internal128_t` builds a `%Q` format string from stream flags and precision, then calls `quadmath_snprintf`.
  - `std::operator>>` parses with `strtoflt128` and restores unread characters on parse failure.
- Intel/test path:
  - Formatting helpers such as `format_float_string`, `round_string_up_at`, and conversion/evaluation helpers synthesize decimal strings from arithmetic.
  - Extraction still uses a read-then-interpret flow and throws on malformed complete input.
- Error handling uses `BOOST_MATH_THROW_EXCEPTION` for formatting allocation/failure and invalid parse cases.

## Control Flow

The header includes cstdfloat type, limits, and cmath support, then rejects configurations where cmath/libquadmath support is disabled. The implementation is enabled only for internal float128 with libquadmath support.

Input starts with `read_string_while`, which uses an istream sentry, peeks and advances the stream buffer while characters are in the permitted set, and sets `eofbit` or `failbit` as appropriate. GNU extraction converts the collected string with `strtoflt128`; if conversion stops before the full string, it puts the collected characters back, marks failure, and throws. GNU insertion mirrors the stream flags/locale/precision into a temporary stream, builds a compact format string with optional sign/showpoint flags and `e`, `f`, or `g` notation, tries a fixed 64-byte buffer, and allocates a larger buffer when needed.

The Intel path follows a longer synthesized flow: convert the binary value to decimal digits, round according to requested precision, arrange fixed/scientific/general notation, and parse input strings back to the extended type using helper arithmetic.

## Dependencies

- Local cstdfloat headers: `cstdfloat_types.hpp`, `cstdfloat_limits.hpp`, and `cstdfloat_cmath.hpp`.
- Standard headers: `<cstddef>`, `<istream>`, `<ostream>`, `<sstream>`, `<stdexcept>`, and `<string>`, with additional `<cstring>` and `<cctype>` in the Intel path.
- Boost helpers: `assert.hpp`, `nothrow.hpp`, and `throw_exception.hpp`.
- External runtime on GNU: `quadmath_snprintf` and `strtoflt128`.

## Integration Points

The stream overloads are added in `namespace std` so ordinary `operator<<` and `operator>>` calls work for `boost::float128_t`/`float_internal128_t`. `cstdfloat_complex.hpp` depends on this file before enabling complex stream operators. Formatting behavior also affects diagnostics, serialization, CSV-style input, and any Boost component that writes numeric values through standard streams.

## Risks

- The input scanner consumes a broad set of characters that may form `inf`, `infinity`, or `nan`; malformed strings can temporarily consume too much before putting characters back.
- The GNU output path uses a small stack buffer first and manual dynamic allocation on overflow; allocation failure and cleanup paths must remain exception-safe.
- Stream flags are only partially mapped to quadmath format strings; locale-specific formatting is copied into a temporary stream but libquadmath formatting itself is C-style.
- The Intel synthesized path is complex and numerically sensitive, especially around rounding, subnormals, very large exponents, and exact halfway cases.
- Throwing during stream extraction/insertion may surprise callers that expect only stream state changes.

## Test and Build Signals

Build coverage should include GNU/libquadmath and Intel/test-emulated branches. Runtime tests should round-trip default, fixed, scientific, showpoint, showpos, high precision, tiny, huge, zero, negative zero, infinity, and NaN values. Input tests should include CSV delimiters, partial malformed tokens, EOF behavior, and putback correctness after failure.
