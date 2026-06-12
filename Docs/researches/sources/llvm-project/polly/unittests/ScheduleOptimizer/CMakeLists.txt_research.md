# Research: sources/llvm-project/polly/unittests/ScheduleOptimizer/CMakeLists.txt

## Purpose

This CMake file registers the Polly schedule optimizer unit-test executable `ScheduleOptimizerTests`.

## Important APIs and Data Structures

The only build API used is `add_polly_unittest(ScheduleOptimizerTests ScheduleTreeTransformTest.cpp)`. The data it declares is the test target name and its single C++ source.

## Control Flow

During CMake configuration, Polly's unit-test macro consumes the target name and source list, creates a gtest-based test binary, and wires it into the surrounding Polly test infrastructure.

## Dependencies

It depends on the Polly CMake environment having defined `add_polly_unittest` and on `ScheduleTreeTransformTest.cpp` compiling against Polly, ISL, and GoogleTest.

## Integration Points

The file is the integration point between `ScheduleTreeTransformTest.cpp` and the build system's unit-test discovery.

## Risks

Because the source list is minimal, any rename or split of the test source must update this file. Missing macro definitions indicate the file is being configured outside Polly's unit-test context.

## Test and Build Signals

The build signal is creation of the `ScheduleOptimizerTests` target. The test signal is that the target runs the `ScheduleTreeTransform.getPartialTilePrefixes` test.
