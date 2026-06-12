# Research: sources/meson/test cases/common/123 custom target directory install/test.json

## Purpose
JSON metadata fixture for `sources/meson/test cases/common/123 custom target directory install` controlling Meson test harness behavior or expected results.

Source size: 237 bytes. Parent fixture/directory: `sources/meson/test cases/common/123 custom target directory install`.

## Important APIs/Data Structures
- JSON object with keys: installed.
- Keys are consumed as declarative data by run_project_tests.py rather than as executable API.

## Control Flow
- The project-test harness loads this JSON before running the fixture and applies options such as expected stdout, installed files, matrix entries, or skip metadata.
- The file has no runtime control flow of its own.

## Dependencies
- Parsed by Python json in run_project_tests.py.
- Semantics depend on the adjacent test-case sources and meson.build/CMake files.

## Integration Points
- Attached to the test directory `sources/meson/test cases/common/123 custom target directory install`.
- Changes alter how the harness configures, skips, validates, or interprets the fixture.

## Risks
- Malformed JSON or stale expected values can turn a valid build into a harness failure.
- Because this is declarative, key names must remain synchronized with run_project_tests.py.

## Test/Build Signals
- Validated indirectly when the parent project test is loaded and executed by run_project_tests.py.
