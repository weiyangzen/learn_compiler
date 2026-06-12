# Research: sources/meson/test cases/linuxlike/13 cmake dependency/test.json

## Purpose
This JSON file supplies metadata for the `13 cmake dependency` fixture in the `linuxlike` Meson test family. It constrains how the outer Meson test runner sets up, skips, validates, or inspects the fixture beyond the `meson.build` file.

## Important APIs/Data Structures
Top-level JSON keys are `env`, `stdout`, `tools`. Important data structures are JSON objects, arrays, string patterns, expected installed paths, expected outputs, environment overrides, and skip/fail metadata consumed by Meson's test runner.

## Control Flow
JSON has no executable control flow. The effective control flow happens when the Meson test harness reads these keys before setup, after build, during install validation, or while checking test output.

## Dependencies
This metadata depends on the sibling fixture files and on Meson's project-test harness understanding the documented keys. Literal strings referenced by the file include `env`, `CMAKE_PREFIX_PATH`, `@ROOT@/cmake_fake1;@ROOT@/cmake_fake2:@ROOT@/cmake_pref_env`, `PATH`, `@ROOT@/cmake_fake3/bin:@PATH@`, `stdout`, `line`, `WARNING: Could not find and exact match for the CMake dependency cmMesonTestF1.`, `    ['CMMesonTESTf1::evil_non_standard_target']`, `tools`, `cmake`, `>=3.11`.

## Integration Points
The file integrates with Meson's `run_project_tests.py` style harness rather than the build backend directly. It augments `meson setup`, build, install, and `meson test` behavior for the same fixture directory.

## Risks
environment setup must match the fixture's dependency discovery assumptions and diagnostic matching can be brittle across tool versions.

## Test/Build Signals
Signals are harness-level: the fixture should be skipped, configured, built, installed, or output-checked exactly as this JSON metadata requests. A mismatch usually appears as a project-test failure rather than a compiler diagnostic.
