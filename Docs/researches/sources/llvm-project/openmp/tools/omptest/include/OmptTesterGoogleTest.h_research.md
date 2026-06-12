# Research: sources/llvm-project/openmp/tools/omptest/include/OmptTesterGoogleTest.h

## Purpose
This header provides the GoogleTest-backed ompTest fixture and test macros.

## Important APIs/data structures
It defines `testing::OmptTestCase` with `SequenceAsserter`, `SetAsserter`, and `EventReporter`, and `testing::OmptTestCaseXFail` for expected-failure tests. It redefines `TEST` and defines `TEST_XFAIL` to use these fixtures.

## Control flow
`SetUp` subscribes the sequence asserter, set asserter, and reporter to `OmptCallbackHandler`. `TearDown` flushes traced devices, clears subscribers, and reports a GoogleTest failure if the actual asserter states do not match the fixture's pass/fail expectation.

## Dependencies
It includes assertion, alias, event, asserter, callback, and globals headers, sets `GTEST_DONT_DEFINE_TEST`, and includes `gtest/gtest.h`.

## Integration points
`OmptTester.h` includes this header when not building standalone. Test sources using `TEST` are transparently bound to OMPT-aware fixtures instead of plain GoogleTest fixtures.

## Risks
Macro replacement of `TEST` can surprise code that expects standard GoogleTest semantics. Subscribers must be cleared during teardown to avoid callbacks reaching destroyed fixtures.

## Test/build signals
Compile success requires embedded or linked GoogleTest. Runtime pass/fail is reflected through `ADD_FAILURE()` in fixture teardown after asserter state checks.
