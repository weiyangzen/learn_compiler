# Research: sources/llvm-project/polly/unittests/Support/CMakeLists.txt

## Purpose

This CMake file registers Polly support-layer unit tests for ISL helper support.

## Important APIs and Data Structures

It invokes `add_polly_unittest(ISLToolsTests ISLTools.cpp)`. The target name `ISLToolsTests` and source `ISLTools.cpp` are the only local build declarations.

## Control Flow

At configure time, Polly's unit-test macro creates the test binary, adds the source to it, and connects it to the normal unit-test target graph.

## Dependencies

It depends on the parent Polly unit-test CMake machinery and on `ISLTools.cpp` resolving Polly support headers plus gtest/gmock.

## Integration Points

The file ties support helper tests into the Polly test suite, separate from the larger ISL regression suite.

## Risks

Any source rename or target grouping change must be reflected here. Configuring this file without the Polly test harness will fail because `add_polly_unittest` is not a standard CMake command.

## Test and Build Signals

The useful signal is successful creation and execution of `ISLToolsTests`, especially the iterator coverage in `Support.isl_iterator`.
