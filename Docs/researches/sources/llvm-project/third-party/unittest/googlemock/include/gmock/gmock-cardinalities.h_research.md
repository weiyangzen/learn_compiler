# Research: sources/llvm-project/third-party/unittest/googlemock/include/gmock/gmock-cardinalities.h

## Purpose
This GoogleMock header declares the cardinality interface used to express how many times a mock expectation may or must be called.

## Important APIs/data structures
`testing::CardinalityInterface` is the abstract implementation interface with conservative lower/upper bounds, satisfaction checks, saturation checks, and description output. `testing::Cardinality` is the copyable immutable value wrapper around `std::shared_ptr<const CardinalityInterface>`. Factory functions declare common cardinalities: `AtLeast`, `AtMost`, `AnyNumber`, `Between`, `Exactly`, and `MakeCardinality`.

## Control flow
The wrapper forwards all behavior to its implementation object. `IsOverSaturatedByCallCount` combines saturation and satisfaction checks to detect calls beyond the allowed maximum. The concrete factory implementations are declared here but defined elsewhere in GoogleMock.

## Dependencies
It includes `<limits.h>`, `<memory>`, `<ostream>`, `gmock/internal/gmock-port.h`, and `gtest/gtest.h`. Export visibility is controlled by `GTEST_API_`, and MSVC warning suppression is applied around the public declarations.

## Integration points
Expectation builders such as `.Times(...)` use these cardinalities to evaluate call counts and format diagnostics. Custom cardinalities can be added by deriving from `CardinalityInterface` and wrapping with `MakeCardinality`.

## Risks
A default-constructed `Cardinality` holds a null implementation and is only safe as a placeholder before assignment. Incorrect custom implementations can give misleading conservative bounds or inconsistent satisfaction/saturation behavior. Factory definitions must remain ABI-compatible with these declarations.

## Test/build signals
Signals include successful linking of the factory functions, correct `.Times(Exactly(n))`, `.Times(AtLeast(n))`, and related expectation behavior, and readable diagnostics from `DescribeTo` and `DescribeActualCallCountTo`.
