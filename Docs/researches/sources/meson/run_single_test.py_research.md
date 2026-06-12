# Research: sources/meson/run_single_test.py

## Purpose
Developer utility for running one Meson project test directory while honoring the same test.json expansion and runner rules as the full project-test harness.

Source size: 4213 bytes. Parent fixture/directory: `sources/meson`.

## Important APIs/Data Structures
- main parses the case path, Meson extra args, selected subtests, backend/cross/native files, tmpdir, and quick mode.
- should_fail infers expected failing/warning categories from the parent directory name.

## Control Flow
- Initializes symlinks on non-Windows, backend commands, compiler/tool detection unless --quick is used, wraps the case in TestCategory/TestDef, expands test.json, optionally filters subtests, runs each via run_project_tests.run_test, then prints PASS/FAIL/SKIP summaries.

## Dependencies
- Imports mlog and is_windows from mesonbuild plus TestDef, TestCategory, load_test_json, run_test, BuildStep, setup/detect helpers, and handle_meson_skip_test from sibling runner files.

## Integration Points
- Shares the same per-case execution path as run_project_tests.py, making it a narrow entry point for debugging fixtures listed under test cases/**.

## Risks
- Failure-category inference is name-based and may not match every warning/failing fixture layout.
- Quick mode skips compiler/tool checks, so later failures may be less explanatory.

## Test/Build Signals
- Return status is 1 if any selected subtest fails, otherwise 0; terminal output gives per-subtest PASS/FAIL/SKIP and reason/log snippets.
