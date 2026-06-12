# Research: sources/yasm/cmake/modules/YasmMacros.cmake

## Purpose
This CMake module defines reusable macros for Yasm tests, modules, and generated sources in the CMake build.

## Important APIs/Data Structures
Important macros are `YASM_ADD_UNIT_TEST`, `YASM_ADD_TEST_EXECUTABLE`, `YASM_ADD_MODULE`, `YASM_GENPERF`, `YASM_RE2C`, and `YASM_GENMACRO`. They manipulate `YASM_MODULES_SRC`, `YASM_MODULES`, executable output paths, and custom commands.

## Control Flow
Unit-test macros create test executables and register them with CTest. Module macros append module sources/names. Generator macros look up helper tool target locations and add custom commands for perfect-hash, re2c, and macro-generated C outputs.

## Dependencies
Depends on CMake target properties, CTest, helper targets `genperf`, `re2c`, and `genmacro`, and the global option `YASM_BUILD_TESTS`.

## Integration Points
Included by top-level CMake and used by subdirectory build files to keep generated-source and module declarations consistent.

## Risks
Older `LOCATION` target property usage reflects old CMake style and may be problematic with newer policies. Argument parsing in `YASM_ADD_UNIT_TEST` is minimal and assumes the optional `TESTNAME` layout exactly.

## Test/Build Signals
Signals include generated custom-command outputs, registered CTest tests, and successful module builds.
