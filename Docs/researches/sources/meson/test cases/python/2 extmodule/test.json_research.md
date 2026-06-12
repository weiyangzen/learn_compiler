# Research: sources/meson/test cases/python/2 extmodule/test.json

## Purpose
This JSON file supplies metadata for the `2 extmodule` fixture in the `python` Meson test family. It constrains how the outer Meson test runner sets up, skips, validates, or inspects the fixture beyond the `meson.build` file.

## Important APIs/Data Structures
Top-level JSON keys are `installed`. Important data structures are JSON objects, arrays, string patterns, expected installed paths, expected outputs, environment overrides, and skip/fail metadata consumed by Meson's test runner.

## Control Flow
JSON has no executable control flow. The effective control flow happens when the Meson test harness reads these keys before setup, after build, during install validation, or while checking test output.

## Dependencies
This metadata depends on the sibling fixture files and on Meson's project-test harness understanding the documented keys. Literal strings referenced by the file include `installed`, `type`, `python_file`, `file`, `usr/@PYTHON_PLATLIB@/blaster.py`, `python_lib`, `usr/@PYTHON_PLATLIB@/tachyon`, `py_implib`, `usr/@PYTHON_PURELIB@/pure/blaster.py`, `usr/@PYTHON_PLATLIB@/nested/blaster.py`, `usr/@PYTHON_PLATLIB@/nested/tachyon`, `usr/@PYTHON_PLATLIB@/subinst/printer.py`, `usr/@PYTHON_PLATLIB@/subinst/submod/printer.py`, `usr/lib/tachyon`.

## Integration Points
The file integrates with Meson's `run_project_tests.py` style harness rather than the build backend directly. It augments `meson setup`, build, install, and `meson test` behavior for the same fixture directory.

## Risks
install assertions are sensitive to destination layout.

## Test/Build Signals
Signals are harness-level: the fixture should be skipped, configured, built, installed, or output-checked exactly as this JSON metadata requests. A mismatch usually appears as a project-test failure rather than a compiler diagnostic.
