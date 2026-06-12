# Research: sources/llvm-project/third-party/unittest/googletest/include/gtest/internal/gtest-param-util.h

## Purpose

This private header implements the core data model for Google Test value-parameterized tests. It provides parameter generators, generator iterators, registration records for `TEST_P`/`INSTANTIATE_TEST_SUITE_P`, Cartesian-product support, and conversion helpers used by public parameterized-test APIs.

## Important APIs/Data Structures

- `TestParamInfo<ParamType>` stores a parameter value and its index for naming.
- `PrintToStringParamName` is a public name generator based on `PrintToString`.
- `ParamIteratorInterface<T>`, `ParamIterator<T>`, `ParamGeneratorInterface<T>`, and `ParamGenerator<T>` define the generator/iterator abstraction.
- Concrete generators include `RangeGenerator<T, IncrementT>`, `ValuesInIteratorRangeGenerator<T>`, `ValueArray<Ts...>`, `CartesianProductGenerator<T...>`, and `ParamGeneratorConverter<From, To>`.
- `ParameterizedTestFactory<TestClass>`, `TestMetaFactoryBase<ParamType>`, and `TestMetaFactory<TestSuite>` create concrete test instances with parameters.
- `ParameterizedTestSuiteInfoBase`, `ParameterizedTestSuiteInfo<TestSuite>`, and `ParameterizedTestSuiteRegistry` collect test patterns and instantiations before registering concrete tests.
- `TypeParameterizedTestSuiteRegistry` tracks defined versus instantiated type-parameterized suites.
- `MarkAsIgnored` and `InsertSyntheticTestCase` support ignored or synthetic reporting for uninstantiated suites.

## Control Flow

Public parameterized-test macros record test patterns and generator factories in a `ParameterizedTestSuiteInfo`. During registration, `RegisterTests` iterates every test pattern, every instantiation, and every generated parameter. It validates generated parameter names, detects duplicates, constructs final suite/test names, and calls `MakeAndRegisterTestInfo` with a newly created parameterized factory. If no instantiations produce tests, it inserts a synthetic test case. Generator iterators own cloneable implementations; comparison validates that iterators come from the same base generator. Cartesian product iteration advances the last component and carries to earlier components when an iterator reaches its end.

## Dependencies

The header includes standard iterator, map, memory, set, tuple, type trait, utility, and vector headers. Google Test dependencies are `gtest/gtest-printers.h`, `gtest/gtest-test-part.h`, `gtest/internal/gtest-internal.h`, and `gtest/internal/gtest-port.h`. It uses `Message`, `PrintToString`, `CodeLocation`, `TestFactoryBase`, `SuiteApiResolver`, `GetTypeId`, `CheckedDowncastToActualType`, `FlatTuple`, and port character helpers.

## Integration Points

`gtest/gtest-param-test.h` supplies public factory functions such as `ValuesIn`, while this file supplies the implementation types those functions return. `UnitTest` invokes registry registration before running tests. The generated factories integrate with `TestWithParam` through `TestClass::SetParam`.

## Risks

Parameter generation can outlive source containers, so generators must copy values where needed. Name generation must produce non-empty alphanumeric/underscore names and must avoid duplicates within each instantiation. Iterator equality across different generators aborts deliberately. `RangeGenerator` assumes progress under repeated `value + step` and `operator<`; bad step values can create infinite loops at construction. Registry type identity must catch accidental reuse of the same suite name with different fixtures.

## Test/Build Signals

Tests should cover `Range`, `Values`, `ValuesIn`, Cartesian products, parameter conversion, custom name generators, duplicate/invalid parameter names, empty generator handling, and synthetic uninstantiated reporting. Build signals include template conversion correctness for heterogeneous `Values` and tuple Cartesian products.
