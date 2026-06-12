# Research: sources/meson/test cases/rewrite/6 extra_files/addExtraFiles.json

## Purpose
This JSON file supplies metadata for the `6 extra_files` fixture in the `rewrite` Meson test family. It constrains how the outer Meson test runner sets up, skips, validates, or inspects the fixture beyond the `meson.build` file.

## Important APIs/Data Structures
Top-level JSON keys are none parsed. Important data structures are JSON objects, arrays, string patterns, expected installed paths, expected outputs, environment overrides, and skip/fail metadata consumed by Meson's test runner.

## Control Flow
JSON has no executable control flow. The effective control flow happens when the Meson test harness reads these keys before setup, after build, during install validation, or while checking test output.

## Dependencies
This metadata depends on the sibling fixture files and on Meson's project-test harness understanding the documented keys. Literal strings referenced by the file include `type`, `target`, `trivialprog1`, `operation`, `extra_files_add`, `sources`, `a2.hpp`, `a1.hpp`, `trivialprog2`, `a7.hpp`, `trivialprog3`, `a5.hpp`, `trivialprog4`, `trivialprog5`, `a3.hpp`, `trivialprog7`, `a6.hpp`, `trivialprog8`, plus 8 more.

## Integration Points
The file integrates with Meson's `run_project_tests.py` style harness rather than the build backend directly. It augments `meson setup`, build, install, and `meson test` behavior for the same fixture directory.

## Risks
schema drift or stale paths can make the harness validate the wrong behavior.

## Test/Build Signals
Signals are harness-level: the fixture should be skipped, configured, built, installed, or output-checked exactly as this JSON metadata requests. A mismatch usually appears as a project-test failure rather than a compiler diagnostic.
