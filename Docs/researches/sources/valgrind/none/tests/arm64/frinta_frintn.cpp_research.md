# Research: sources/valgrind/none/tests/arm64/frinta_frintn.cpp

## Purpose
`frinta_frintn.cpp` is an extra AArch64 regression test for bug 484426. It extends coverage beyond a supplied single-precision `frinta` case by checking scalar and vector `frinta`/`frintn` behavior for `double` and `float`.

## Important APIs/Data Structures
- `test_frinta<T>(T input, T expected)` runs scalar `frinta` on either `d0` for `double` or `s0` for `float`, then asserts the exact expected value.
- `test_frinta_fullvec<T>(T* input, T* expected)` runs full 128-bit vector `frinta` as `v22.2d` for doubles or `v22.4s` for floats.
- `test_frinta_halfvec(float* input, float* expected)` runs the 64-bit `v22.2s` float vector form.
- `test_frintn<T>`, `test_frintn_fullvec<T>`, and `test_frintn_halfvec(...)` mirror the `frinta` helpers for round-to-nearest-even.
- `std::is_same_v<double, T>` inside `if constexpr` selects the inline assembly width at compile time.

## Control Flow
Each helper loads input memory into an FP/SIMD register with `ldr`, executes one rounding instruction, stores the result back to local storage, and compares with `assert()`. `main()` first tests scalar `frinta` for positive and negative half-way values, then tests full-vector double and float forms plus half-vector float forms. It then repeats the same inputs for `frintn`, using expected values that distinguish away-from-zero rounding from tie-to-even rounding.

## Dependencies
- `<type_traits>` provides `std::is_same_v` for compile-time type dispatch.
- `<cassert>` provides runtime equality checks.
- GNU-style inline assembly is required, including AArch64 FP/SIMD register names (`s0`, `d0`, `q22`, `q23`, `v22`, `v23`) and `frinta`/`frintn` mnemonics.
- The test assumes IEEE-style exact representation for the selected half-way decimal constants in `float` and `double`.

## Integration Points
- Intended for Valgrind's ARM64 none-test suite, where direct inline assembly checks Valgrind's implementation of AArch64 rounding instructions.
- Bug 484426 integration is explicit in the file header comment: this test fills coverage gaps for double precision and vector forms.
- The scalar helpers and vector helpers are independent, so a failure narrows the affected instruction encoding class.
- Template instantiation keeps scalar float and double tests in one source file while still emitting type-specific assembly.

## Risks
- Several double expected arrays use comma-separated values such as `{2.0, 2,0}`, which initialize more elements than the two checked positions imply; the checked first two entries still match the apparent expected values, but the spelling is easy to misread and could hide intent.
- Exact `==` assertions are appropriate for integer-valued rounding outputs here, but future non-half-way cases would need care around NaN, signed zero, and exception behavior.
- Inline assembly constraints use pointer variables as memory addresses; compiler support and optimization behavior are tied to GCC/Clang-compatible AArch64 semantics.
- The program has no explicit `return 0;` in `main()`, relying on C++'s implicit successful return.

## Test/Build Signals
- Build success requires a C++ compiler targeting AArch64 with support for `if constexpr` and the relevant FP/SIMD instructions.
- Runtime success is normal process exit after all assertions pass.
- Assertion failure identifies a mismatch in scalar, full-vector, or half-vector rounding behavior, depending on the helper active at the time.
- There is no printed progress output, so external test harnesses rely on exit status.
