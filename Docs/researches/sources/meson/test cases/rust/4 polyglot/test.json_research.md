# Research: sources/meson/test cases/rust/4 polyglot/test.json

## Purpose
This JSON file supplies metadata for the `4 polyglot` fixture in the `rust` Meson test family. It constrains how the outer Meson test runner sets up, skips, validates, or inspects the fixture beyond the `meson.build` file.

## Important APIs/Data Structures
Top-level JSON keys are `installed`. Important data structures are JSON objects, arrays, string patterns, expected installed paths, expected outputs, environment overrides, and skip/fail metadata consumed by Meson's test runner.

## Control Flow
JSON has no executable control flow. The effective control flow happens when the Meson test harness reads these keys before setup, after build, during install validation, or while checking test output.

## Dependencies
This metadata depends on the sibling fixture files and on Meson's project-test harness understanding the documented keys. Literal strings referenced by the file include `installed`, `type`, `exe`, `file`, `usr/bin/prog-stuff_clib_both_libraries`, `pdb`, `usr/bin/stuff_clib_both_libraries.pdb`, `shared_lib`, `platform`, `gcc`, `usr/lib/stuff_clib_both_libraries`, `msvc`, `usr/bin/stuff_clib_both_libraries.dll`, `usr/lib/stuff_clib_both_libraries.dll.lib`, `usr/lib/libstuff_clib_both_libraries.a`, `usr/bin/prog-stuff_clib_shared_library`, `usr/bin/stuff_clib_shared_library.pdb`, `usr/lib/stuff_clib_shared_library`, plus 52 more.

## Integration Points
The file integrates with Meson's `run_project_tests.py` style harness rather than the build backend directly. It augments `meson setup`, build, install, and `meson test` behavior for the same fixture directory.

## Risks
install assertions are sensitive to destination layout.

## Test/Build Signals
Signals are harness-level: the fixture should be skipped, configured, built, installed, or output-checked exactly as this JSON metadata requests. A mismatch usually appears as a project-test failure rather than a compiler diagnostic.
