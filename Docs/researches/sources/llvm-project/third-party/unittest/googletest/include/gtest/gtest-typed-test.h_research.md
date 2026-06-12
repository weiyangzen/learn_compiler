# Research: sources/llvm-project/third-party/unittest/googletest/include/gtest/gtest-typed-test.h

## Purpose

`gtest-typed-test.h` defines GoogleTest's typed and type-parameterized test macros. Typed tests run a fixture template over a fixed type list at definition time, while type-parameterized tests let a reusable pattern be defined in a header and instantiated later with one or more type lists.

## Important APIs and Data Structures

- `TYPED_TEST_SUITE(CaseName, Types[, NameGenerator])` declares the type list and optional generated suffix names for typed tests.
- `TYPED_TEST(CaseName, TestName)` defines and registers a typed test for every type in the suite's type list.
- `TYPED_TEST_SUITE_P(SuiteName)` starts a reusable type-parameterized test suite pattern.
- `TYPED_TEST_P(SuiteName, TestName)` defines a test pattern inside an internal generated namespace.
- `REGISTER_TYPED_TEST_SUITE_P(SuiteName, ...)` records the names of all test patterns in the suite.
- `INSTANTIATE_TYPED_TEST_SUITE_P(Prefix, SuiteName, Types[, NameGenerator])` instantiates the reusable pattern for concrete types.
- Legacy `*_TEST_CASE*` aliases remain available unless `GTEST_REMOVE_LEGACY_TEST_CASEAPI_` is set.
- Internal macro-generated names store type lists, name generators, pattern state, and registered test names.

## Control Flow

For ordinary typed tests, `TYPED_TEST_SUITE` creates internal typedefs for the normalized type list and name generator. Each `TYPED_TEST` macro creates a fixture-derived class template and immediately registers all concrete type instantiations through `internal::TypeParameterizedTest::Register`.

For type-parameterized tests, `TYPED_TEST_SUITE_P` creates a static state object, `TYPED_TEST_P` records each test name while defining class templates, `REGISTER_TYPED_TEST_SUITE_P` validates that the registered names match the definitions, and `INSTANTIATE_TYPED_TEST_SUITE_P` expands the pattern over a concrete type list through `internal::TypeParameterizedTestSuite::Register`.

## Dependencies

The header depends on `gtest/internal/gtest-internal.h`, `gtest/internal/gtest-port.h`, and `gtest/internal/gtest-type-util.h`. It relies on internal utilities such as `GenerateTypeList`, `NameGeneratorSelector`, `GenerateNames`, `TemplateSel`, `Templates`, `TypedTestSuitePState`, `TypeParameterizedTest`, and `TypeParameterizedTestSuite`.

## Integration Points

`gtest.h` includes this header, making typed-test macros available to all GoogleTest users. The generated classes derive from user fixture templates, so they integrate with normal fixture setup/teardown, assertions, event reporting, and `UnitTest` registration. Optional name generators integrate type metadata into generated test names.

## Risks

The macros depend heavily on generated symbol names and static registration; changes can cause duplicate symbols, missed tests, or invalid tests when included from multiple translation units. The test-suite prefix for instantiation must be non-empty. Type-name generators must produce valid unique suffixes. Legacy aliases intentionally emit deprecation static assertions while preserving compatibility.

## Test and Build Signals

Build signals include compiling typed fixtures that use `TypeParam`, `TestFixture`, dependent base members, custom name generators, reusable suite patterns in headers, and legacy aliases where enabled. Runtime signals include expected test counts per type, correct generated names, registration failures for missing or extra pattern names, and normal fixture lifecycle execution for each type instantiation.
