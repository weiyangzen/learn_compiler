# Research: sources/meson/test cases/unit/116 empty project/expected_mods.json

## Purpose
This JSON file supplies metadata for the `116 empty project` fixture in the `unit` Meson test family. It constrains how the outer Meson test runner sets up, skips, validates, or inspects the fixture beyond the `meson.build` file.

## Important APIs/Data Structures
Top-level JSON keys are `stdlib`, `meson`. Important data structures are JSON objects, arrays, string patterns, expected installed paths, expected outputs, environment overrides, and skip/fail metadata consumed by Meson's test runner.

## Control Flow
JSON has no executable control flow. The effective control flow happens when the Meson test harness reads these keys before setup, after build, during install validation, or while checking test output.

## Dependencies
This metadata depends on the sibling fixture files and on Meson's project-test harness understanding the documented keys. Literal strings referenced by the file include `stdlib`, `modules`, `__future__`, `__main__`, `_abc`, `_ast`, `_bisect`, `_blake2`, `_bz2`, `_codecs`, `_collections`, `_collections_abc`, `_compat_pickle`, `_compression`, `_datetime`, `_frozen_importlib`, `_frozen_importlib_external`, `_functools`, plus 220 more.

## Integration Points
The file integrates with Meson's `run_project_tests.py` style harness rather than the build backend directly. It augments `meson setup`, build, install, and `meson test` behavior for the same fixture directory.

## Risks
environment setup must match the fixture's dependency discovery assumptions.

## Test/Build Signals
Signals are harness-level: the fixture should be skipped, configured, built, installed, or output-checked exactly as this JSON metadata requests. A mismatch usually appears as a project-test failure rather than a compiler diagnostic.
