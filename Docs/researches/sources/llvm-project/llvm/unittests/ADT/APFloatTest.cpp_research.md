# Research: sources/llvm-project/llvm/unittests/ADT/APFloatTest.cpp

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/llvm-project/llvm/unittests/ADT/APFloatTest.cpp`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/llvm-project/llvm/unittests/ADT/APFloatTest.cpp/chunk-32df7502749a-00001-of-00002_research.md` |
| 2 | 262144-466244 | `Docs/researches/chunks/sources/llvm-project/llvm/unittests/ADT/APFloatTest.cpp/chunk-32df7502749a-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-32df7502749a-00001-of-00002`

## `sources/llvm-project/llvm/unittests/ADT/APFloatTest.cpp`

Purpose: GoogleTest unit coverage for LLVM `APFloat`, especially IEEE-like arbitrary-precision floating semantics, string parsing/printing, classification, arithmetic edge cases, conversions, NaN payload/sign behavior, denormals, and special formats such as x87 extended, PPC double-double, TF32, float8/float6/float4 variants.

Important symbols and helpers:
- `convertToErrorFromString`, `convertToDoubleFromString`, `convertToString`: local helpers around `APFloat::convertFromString`, `toString`, and error consumption.
- `llvm::detail::IEEEFloatUnitTestHelper`: test-only accessor for internal `IEEEFloat::addOrSubtractSignificand`, setting `sign`, `exponent`, and `significand.part` directly.
- `APFloatConvertFromAPIntParamTest`: parameterized tests over `IEEEhalf`, `BFloat`, `IEEEsingle`, `IEEEdouble`, `IEEEquad`.
- `nanbitsFromAPInt`, `DD`, `makeDoubleAPFloat`: utilities for NaN bit-pattern checks and PPC double-double construction.
- Many tests compare exact bit patterns with `bitcastToAPInt()` and `bitwiseIsEqual()`, not just numeric equality.

Visible test coverage:
- NaN behavior: `isSignaling`, quiet/signaling NaN creation, payload masking, conversion of sNaN to qNaN, NaN string spellings, NaN propagation in min/max/arithmetic.
- Neighbor stepping: `next()` across infinities, zeros, NaNs, denormal/normal boundaries, largest/smallest values, and quad binades.
- Arithmetic: `fusedMultiplyAdd`, `add`, `subtract`, `multiply`, `divide`, `mod`, `remainder`, plus operator overload smoke tests.
- Floating classifications: `isNegative`, `isNormal`, `isFinite`, `isInfinity`, `isNaN`, `isFiniteNonZero`, `isInteger`, `isSmallestNormalized`.
- Numeric helpers: `abs`, `neg`, `ilogb`, `scalbn`, `frexp`, `roundToIntegral`, `getExactInverse`.
- Constants/factories: `getOne`, `getLargest`, `getSmallest`, `getSmallestNormalized`, `getZero`, `copySign`.
- Conversions: float format conversion, integer conversion, `APInt` to `APFloat`, subnormal handling, bfloat behavior, float8 unsigned-zero formats.
- String parser/formatter: decimal/hex input, zero forms, large exponents, null-containing `StringRef`s, malformed input diagnostics, special values, and output formatting.

Dependencies:
- LLVM ADT/support headers: `APFloat.h`, `APSInt.h`, `Hashing.h`, `SmallString.h`, `SmallVector.h`, `StringExtras.h`, `Error.h`, `FormatVariadic.h`.
- GoogleTest: `gtest/gtest.h`, including death tests under `GTEST_HAS_DEATH_TEST` and `!NDEBUG`.
- Standard library: `<cmath>`, `<limits>`, `<ostream>`, `<string>`, `<tuple>`, `<type_traits>`.

Integration role:
- This file is a regression and conformance suite for `llvm/ADT/APFloat`.
- It guards behavior relied on by LLVM constant folding, IR floating constants, target-specific float formats, parsing/printing, and binary-compatible bit representations.
- Exact status checks such as `opOK`, `opInexact`, `opInvalidOp`, `opOverflow`, `opUnderflow`, and `opDivByZero` make it sensitive to IEEE exception semantics, not just final values.

Risks and maintenance notes:
- Many assertions depend on exact bit encodings and payload preservation; implementation changes to NaN canonicalization, unsigned-zero formats, or PPC double-double layout can break tests even if numeric values appear equivalent.
- Some tables are very large and hand-authored, so failures may be hard to localize without `SCOPED_TRACE` or additional diagnostics.
- Several comments mention legacy PPC double-double TODOs; visible expected bit patterns intentionally preserve current legacy behavior.
- `convertToErrorFromString` checks exact diagnostic strings, so parser error wording is part of the tested surface.
- The chunk ends mid-`PPCDoubleDoubleMultiplySpecial`; later behavior in the file is not visible here and should not be assumed.

Study notes:
- Prefer `bitwiseIsEqual()` when studying `APFloat`; signed zero, NaN payloads, and denormal encodings matter.
- The tests demonstrate that `APFloat` supports nonstandard semantics with different capabilities: some lack signed zero, infinity, or ordinary NaN behavior.
- Rounding-mode behavior is central: many expected results change under `rmNearestTiesToEven`, `rmNearestTiesToAway`, directed rounding, and toward-zero modes.
- String parsing accepts partial exponent forms like `1e`, but reports structured errors for invalid characters, missing significand digits, missing hex exponent, and duplicate dots.

### Chunk 2: `chunk-32df7502749a-00002-of-00002`

## `sources/llvm-project/llvm/unittests/ADT/APFloatTest.cpp`

**Purpose:** This chunk is a dense GoogleTest suite for LLVM `APFloat`, mainly exercising nonstandard floating-point semantics: PowerPC double-double, x87 extended, multiple 8-bit/6-bit/4-bit float formats, TF32, and conversion helpers. It validates arithmetic, rounding, bitcasting, classification, integer conversion, string conversion, `next`, `frexp`, `scalbn`, and exact-log2 behavior.

**Important symbols/configuration:** Visible tests use `TEST`/`TEST_P` plus parameterized fixtures for:
- `PPCDoubleDoubleRoundToIntegralValueTest`
- `PPCDoubleDoubleConvertToIntegerValueTest`
- `PPCDoubleDoubleCompareAbsoluteValueValueTest`
- `PPCDoubleDoubleFrexpValueTest`

Key helper structs include `PPCDoubleDoubleRoundToIntegralTestCase`, `PPCDoubleDoubleConvertToIntegerTestDetails::TestCase`, and `PPCDoubleDoubleFrexpTestDetails::TestCase`. Tests rely heavily on `APFloat::roundingMode`, `APFloat::opStatus`, `APFloat::cmpResult`, `APFloat::Semantics`, `fltSemantics`, `APInt`, `APSInt`, and helper construction of double-double values via `DD` and `makeDoubleAPFloat`.

**Dependencies:** The visible code depends on LLVM ADT numeric types and APIs (`APFloat`, `APInt`, `APSInt`, `SmallString`, `StringRef`, `formatv`, `hash_value`, `scalbn`, `frexp`, `ilogb`, `abs`) and GoogleTest (`TEST`, `TEST_P`, `EXPECT_*`, `ASSERT_*`, `INSTANTIATE_TEST_SUITE_P`, death tests). It also uses C++ standard library facilities such as `std::array`, `std::tuple`, `std::numeric_limits`, `std::underlying_type_t`, `std::size`, `std::vector`, and `std::isnan`.

**Integration role:** This file is a regression and conformance surface for `APFloat` behavior across LLVM-supported floating semantics. The PPC double-double tests are especially ABI/toolchain relevant because PowerPC long-double behavior depends on paired IEEE doubles and canonical high/low-word representations. The small-float tests cover formats used in ML/compiler lowering paths, checking that arithmetic and conversions match wider-reference behavior where expected.

**Visible coverage highlights:**
- PPC double-double: multiply/divide/remainder/mod/FMA, rounding to integral, conversion to/from integers, comparison, absolute comparison, bitwise equality, hashing, sign-copy, factories, denormal detection, `scalbn`, `frexp`, `next`, and APInt conversion boundaries.
- Float8/Float6/Float4: exhaustive pair arithmetic for small formats, bit round-trips, string conversion, `next`, finite-only `FN` behavior, unsigned-zero `FNUZ` behavior, no-inf/no-NaN death tests for some formats.
- Conversions: between E4M3/E5M2 variants, FNUZ variants, double to E8M0FNU, small custom formats, and `convertToDouble`/`convertToFloat` for many semantics.
- Edge semantics: NaN/Inf handling for formats without infinity, signed-value rejection in `Float8E8M0FNU`, unsigned-zero arithmetic normalization, exact power-of-two detection, `hasSignBitInMSB`, and preservation of decimal-string inexact status.

**Risks / things to watch:**
- Several tests assert exact raw bit patterns; legitimate implementation changes to canonicalization or NaN payload/sign handling can break tests even if numeric comparison would pass.
- Some visible comments acknowledge incomplete or questionable behavior, e.g. PPC double-double divide is “sanity check for now,” and one `mod` expected low word is marked suspicious with `TODO: investigate`.
- Parameter arrays index rounding results by the underlying enum value of `APFloat::roundingMode`; enum reordering would silently invalidate the tables.
- Exhaustive pair tests are intentionally broad and may be expensive: Float8 tests iterate 256x256 pairs across multiple operations and formats.
- Death tests are gated by `GTEST_HAS_DEATH_TEST` and `!NDEBUG`, so debug-only API contract checks are not uniformly enforced in release builds.

**Study notes:** Read this chunk as executable documentation for edge-case `APFloat` semantics. PPC double-double values are often represented as `{Hi, Lo}` IEEE double components or two raw 64-bit words inside a 128-bit `APInt`; many expected results validate canonicalization, not just mathematical value. For custom tiny floats, pay attention to suffixes: `FN` means finite-only behavior, `FNUZ` adds unsigned-zero behavior, and `E8M0FNU` is unsigned exponent-only with no true zero and all-ones as NaN.
