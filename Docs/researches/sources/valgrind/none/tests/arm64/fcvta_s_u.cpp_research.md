# Research: sources/valgrind/none/tests/arm64/fcvta_s_u.cpp

## Purpose
This C++ ARM64 regression test extends bug 489338 coverage from library `round()` opcodes to explicit `FCVTAS` and `FCVTAU` instructions. It verifies round-away-from-zero conversion from floating-point values to signed and unsigned integer destinations across float/double and 32/64-bit result widths.

## Important APIs/Data Structures
- `template<typename T, typename U> void test_fcvtas(T input, U expected)` executes signed round-to-nearest-away conversion and asserts the integer result.
- `template<typename T, typename U> void test_fcvtau(T input, U expected)` executes unsigned round-to-nearest-away conversion and asserts the integer result.
- `if constexpr` with `std::is_same_v` selects the exact inline assembly for double versus float sources and 64-bit versus 32-bit destinations.
- `main()` enumerates representative halfway values and zero for all supported template combinations.

## Control Flow
Each template helper takes an input and expected value, stores local pointers to them, selects one of four inline-assembly blocks at compile time, loads the source into `d0` or `s0`, executes `fcvtas` or `fcvtau` into `x0` or `w0`, stores the result, and asserts equality. `main` calls these helpers for positive and negative signed cases and for nonnegative unsigned cases.

## Dependencies
- C++ headers: `<type_traits>`, `<cassert>`, and `<iostream>`; iostream is included but not used by the test body.
- C++17 support for `if constexpr` and `std::is_same_v`.
- AArch64 assembler support for scalar `fcvtas` and `fcvtau` forms.

## Integration Points
The file integrates as a Valgrind ARM64 `none` regression executable. It directly targets Valgrind's lowering of `FCVTAS` and `FCVTAU`, with assertions providing the test signal instead of stdout comparison.

## Risks
- The inline assembly constraints use pointer variables and fixed registers; mistakes in register width or clobbers could hide a conversion failure or create undefined behavior.
- Unsigned tests avoid negative inputs, so they cover positive halfway behavior but not negative-to-unsigned saturation or invalid conversion cases.
- The source assumes `long` and `unsigned long` are 64-bit, matching normal AArch64 LP64 builds.

## Test/Build Signals
Build success requires C++17-capable AArch64 compilation. Runtime success is silent exit with all assertions passing under native execution and Valgrind.
