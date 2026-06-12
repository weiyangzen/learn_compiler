# Research: sources/meson/run_unittests.py

## Purpose
Meson unit-test runner that discovers unittest suites, exposes their classes for unittest fallback, and prefers pytest/xdist when available.

Source size: 4612 bytes. Parent fixture/directory: `sources/meson`.

## Important APIs/Data Structures
- convert_args maps Meson-style unit test selectors and failfast to pytest arguments.
- running_single_tests detects when xdist should be avoided.
- setup_backend strips --backend and stores it in MESON_UNIT_TEST_BACKEND.
- discover_test_cases/import_test_cases discover classes under unittests/*.py.

## Control Flow
- main discovers cases, configures backend side channel, attempts pytest with optional xdist and color/cov settings, and falls back to unittest.main when pytest is unavailable.

## Dependencies
- Imports mesonbuild.coredata for version, python_command/setup_vsenv for subprocess execution, unittest/importlib/subprocess/os/time.

## Integration Points
- Invoked by run_tests.py and usable directly by developers; child unit tests read MESON_UNIT_TEST_BACKEND.

## Risks
- The selector translation from Class.method to pytest -k expressions is string-based.
- xdist is intentionally skipped for single tests but otherwise changes ordering and isolation behavior.

## Test/Build Signals
- Exit code comes from pytest or unittest; final print includes total elapsed time.
