# Research: sources/llvm-project/third-party/unittest/googletest/include/gtest/gtest-param-test.h

## Purpose

`gtest-param-test.h` defines GoogleTest's value-parameterized test API. It lets a fixture run the same `TEST_P` body over values produced by generators such as ranges, explicit lists, containers, booleans, Cartesian products, and converted generator outputs.

## Important APIs and Data Structures

- Generator helpers include `Range`, `ValuesIn`, `Values`, `Bool`, `Combine`, and `ConvertGenerator`.
- Generator return types come from `testing::internal`, including `ParamGenerator<T>`, `ValueArray`, `CartesianProductHolder`, and `ParamConverterGenerator`.
- `TEST_P(test_suite_name, test_name)` defines a parameterized test body and registers its pattern in the parameterized test registry.
- `INSTANTIATE_TEST_SUITE_P(prefix, test_suite_name, generator[, name_generator])` registers concrete instantiations and optional parameter-name generation.
- `GTEST_ALLOW_UNINSTANTIATED_PARAMETERIZED_TEST(T)` marks a parameterized suite as intentionally uninstantiated.
- Deprecated `INSTANTIATE_TEST_CASE_P` remains as a compatibility alias unless legacy APIs are removed.

## Control Flow

`TEST_P` expands into a generated test class derived from the fixture and registers a test pattern at static initialization time with `UnitTest::GetInstance()->parameterized_test_registry()`. `INSTANTIATE_TEST_SUITE_P` creates static helper functions that evaluate the generator and parameter-name function, validates the optional argument count in an unevaluated branch, and registers the instantiation with source location metadata.

At `RUN_ALL_TESTS()` time, the registry expands each pattern and instantiation into concrete test instances. Generator helpers copy or store their source values as needed so parameters remain available when tests execute, not merely when static registration occurs.

## Dependencies

The header depends on `<iterator>`, `<utility>`, `gtest/internal/gtest-internal.h`, `gtest/internal/gtest-param-util.h`, and `gtest/internal/gtest-port.h`. It depends on `TestWithParam` and `WithParamInterface` declarations from `gtest.h` for user fixtures, although this header itself supplies the generator and registration macros.

## Integration Points

`gtest.h` includes this header and provides `WithParamInterface<T>` and `TestWithParam<T>`. The macros integrate with `UnitTest`'s internal parameterized registry, test factory metadata, and test-name validation. `PrintToStringParamName` and user-provided name generators connect parameter values to generated test names.

## Risks

Static initialization order and macro expansion are central to this API; changing registration helper names or registry calls can silently drop parameterized tests. Generators must preserve parameter values until runtime. Name generators must return unique non-empty ASCII alphanumeric/underscore suffixes; invalid names cause registration failures. The macro argument handling intentionally supports an optional second argument and rejects too many arguments through `static_assert`.

## Test and Build Signals

Build signals include compiling fixtures using `TEST_P`, each generator helper, optional custom name generators, and legacy aliases where enabled. Runtime signals include the expected number of instantiated tests, stable parameter values from containers and ranges, valid generated names, successful intentional suppression of uninstantiated warnings, and correct Cartesian product expansion.
