# Research: sources/llvm-project/third-party/unittest/googlemock/include/gmock/gmock-matchers.h

## Purpose

`gmock-matchers.h` provides Google Mock's user-facing matcher library and the internal matcher implementations behind it. It supplies matcher casting, assertion adapters, scalar/string/pointer/object/container/tuple/optional/variant/any/exception matchers, and the `MATCHER*` macro family for defining custom polymorphic matchers. The header complements `gtest/gtest-matchers.h`, which supplies core `Matcher`, `MatcherInterface`, `MatchResultListener`, and related base abstractions.

## Important APIs and Data Structures

- Public matcher casting and assertion adapters include `MatcherCast<T>()`, `SafeMatcherCast<T>()`, `ASSERT_THAT`, and `EXPECT_THAT`.
- Basic public matchers include `_`, `A<T>()`, `An<T>()`, `IsNull()`, `NotNull()`, `Ref()`, `Not()`, `Truly()`, `IsNan()`, float/double equality and near matchers, and two-argument tuple comparators such as `Eq()`, `Lt()`, and `DoubleNear()`.
- String matchers include `StrEq`, `StrNe`, `StrCaseEq`, `StrCaseNe`, `HasSubstr`, `StartsWith`, `EndsWith`, and wide-string overloads when enabled.
- Pointer and object projection matchers include `Pointee`, `Pointer`, `WhenDynamicCastTo`, `Field`, `Property`, `ResultOf`, and `Address`.
- Container and tuple APIs include `SizeIs`, `BeginEndDistanceIs`, `ContainerEq`, `WhenSortedBy`, `WhenSorted`, `Pointwise`, `UnorderedPointwise`, `Contains`, `Each`, `Key`, `Pair`, `FieldsAre`, `ElementsAre`, `ElementsAreArray`, `UnorderedElementsAre`, `UnorderedElementsAreArray`, `IsSupersetOf`, `IsSubsetOf`, `AllOf`, `AnyOf`, `AllOfArray`, `AnyOfArray`, `Args`, and `AllArgs`.
- Value-wrapper matchers include `Optional`, `VariantWith`, `AnyWith`, and exception matchers `Throws` and `ThrowsMessage` when exceptions are available.
- Important internal implementation types include `StringMatchResultListener`, `MatcherCastImpl`, `MatcherBaseImpl`, `TuplePrefix`, `AnythingMatcher`, `RefMatcher`, `StrEqualityMatcher`, `PairMatchBase`, `NotMatcherImpl`, `AllOfMatcherImpl`, `AnyOfMatcherImpl`, `VariadicMatcher`, `FloatingEqMatcher`, `PointeeMatcher`, `FieldMatcher`, `PropertyMatcher`, `ResultOfMatcher`, `QuantifierMatcherImpl`, `ElementsAreMatcherImpl`, `MatchMatrix`, `UnorderedElementsAreMatcherImplBase`, and `ArgsMatcherImpl`.

## Control Flow

Most public factory functions return either a `PolymorphicMatcher<Impl>`, a small polymorphic wrapper with an `operator Matcher<T>()`, or a concrete `Matcher<T>`. Conversion to `Matcher<T>` is deliberately delayed until the matcher is used against an actual argument type, allowing expressions such as `Eq(5)`, `Contains(Gt(2))`, or `Field(&Foo::bar, Lt(10))` to adapt to the eventual value type.

`MatcherCastImpl` selects how to turn a value, polymorphic matcher, or existing monomorphic matcher into `Matcher<T>`. `SafeMatcherCast` adds stronger constraints for monomorphic matcher conversion, including implicit convertibility, reference preservation, and lossless arithmetic conversion. Match evaluation generally calls `MatchAndExplain`, short-circuiting through `Matches` when the listener is not interested, and uses `StringMatchResultListener` plus `MatchPrintAndExplain` to build detailed diagnostics only when needed.

Composition matchers delegate to inner matchers. `Not` negates the inner result and swaps descriptions. `AllOf` evaluates each inner matcher until the first failure, accumulating positive explanations only on success. `AnyOf` stops at the first success and accumulates failure explanations only if all fail. `Args` projects selected tuple fields before matching, while `AllArgs` simply returns the provided matcher.

Container matchers first adapt native arrays and STL-style containers through `StlContainerView` and iterator traits. Ordered `ElementsAre` walks the container once, checking count and per-index matcher results. `Contains`, `Each`, and `Contains(...).Times(...)` share `QuantifierMatcherImpl`, which counts or locates matching elements. Unordered matchers build a `MatchMatrix` of element-to-matcher compatibility and then use `FindMaxBipartiteMatching` through `UnorderedElementsAreMatcherImplBase` to verify exact, subset, or superset pairing requirements.

The `MATCHER` and `MATCHER_P*` macros generate small matcher classes derived from `MatcherBaseImpl`. They provide a nested `gmock_Impl<arg_type>` implementing `MatcherInterface<const arg_type&>`, capture parameters as const members for parameterized variants, and synthesize descriptions with `FormatMatcherDescription` when the user-supplied description string is empty.

## Dependencies

The header includes standard library facilities for algorithms, math, exceptions, functional objects, initializer lists, streams, iterators, limits, memory, strings, type traits, tuples, utilities, and vectors. It directly depends on `gmock/internal/gmock-internal-utils.h`, `gmock/internal/gmock-port.h`, `gmock/internal/gmock-pp.h`, and `gtest/gtest.h`. It uses Google Test facilities such as `Matcher`, `MatcherInterface`, `PolymorphicMatcher`, `MakeMatcher`, `MakePolymorphicMatcher`, `AssertionResult`, `AssertionFailure`, `FloatingPoint`, universal printers, type-name support, string utilities, warning-control macros, and feature gates including RTTI, exceptions, `std::wstring`, and string-view support. At the end it includes `gmock/internal/custom/gmock-matchers.h` so local installations can extend matcher callbacks after all declarations are visible.

## Integration Points

This file is included privately through `gmock/gmock.h` and supplies the matcher vocabulary used by `EXPECT_CALL`, `ON_CALL`, `ASSERT_THAT`, and `EXPECT_THAT`. It integrates with `gmock-function-mocker.h` because generated `gmock_<method>` overloads accept `Matcher<Arg>` parameters and use default `A<Arg>()` matchers. It integrates with Google Test assertion formatting through `MakePredicateFormatterFromMatcher`, which converts a matcher into an `EXPECT_PRED_FORMAT1`/`ASSERT_PRED_FORMAT1` predicate formatter and produces the final failure text. Container matchers integrate with STL-style containers, native arrays, iterator ranges, pair-like objects, tuple-like objects, structured bindings for aggregate fields, and ADL-found `holds_alternative`, `get`, and `any_cast` functions.

## Risks

Matcher conversion rules are intentionally permissive for usability, but unsafe conversions can produce ambiguous overloads or surprising comparisons if `MatcherCast` and `SafeMatcherCast` constraints are weakened. Many implementations store copies of expected values or matcher tuples; changing those storage choices can affect lifetime safety, mutation visibility, and copy cost. Diagnostics rely on listener interest checks; doing too much work when the listener is uninterested would slow common successful tests, while doing too little would degrade failure messages. Unordered container matching depends on a correct bipartite matching implementation and on accurate element/matcher compatibility matrices. Structured-binding support in `FieldsAre` is bounded by explicitly generated overloads up to nineteen fields. Feature-gated paths for RTTI, exceptions, wide strings, string views, and local LLVM changes using `std::begin`/`std::end` need cross-configuration coverage.

## Test and Build Signals

Build coverage should include C++ standards and platforms with and without RTTI, exceptions, wide strings, and string-view support, plus MSVC warning configurations referenced by the header. Compile-time signals include successful instantiation of polymorphic and monomorphic matchers, safe rejection of lossy or reference-breaking `SafeMatcherCast` conversions, `MATCHER_P*` generation through ten parameters, tuple/structured-binding `FieldsAre`, and container matchers over STL containers, native arrays, initializer lists, and iterator ranges. Runtime signals include passing and failing `EXPECT_THAT` diagnostics for scalar, string, pointer, object projection, ordered container, unordered container, optional, variant, any, and exception matchers; correct short-circuiting for `AllOf`/`AnyOf`; accurate match counts for `Contains().Times`; and correct unordered subset/superset behavior when multiple elements can satisfy the same matcher.
