# Research: sources/meson/unittests/failuretests.py

## Purpose

`failuretests.py` dynamically generates small Meson projects to verify error handling, diagnostics, feature warnings, dependency failure behavior, language detection failures, subproject edge cases, and selected output formatting. It is intended for failure modes that are numerous or awkward to represent as static failing test cases.

## Important APIs/Data Structures

- `no_pkgconfig()`: context manager that monkey-patches `shutil.which` and `ExternalProgram._search` so `pkg-config` appears unavailable.
- `FailureTests(BasePlatformTests)`: main test class using temporary source directories.
- Class regex constants: `dnf` matches dependency-not-found errors and `nopkg` matches pkg-config-not-found diagnostics.
- Test harness helpers:
  - `assertMesonRaises()` writes `meson.build` and optional options files, runs setup in-process, and expects a `MesonException` matching a regex.
  - `obtainMesonOutput()` writes a project and returns in-process setup output.
  - `assertMesonOutputs()` and `assertMesonDoesNotOutput()` assert regex presence or absence in setup output.

## Control Flow

`setUp()` creates a fresh temporary source directory and records paths for `meson.build` and option files. `tearDown()` removes that source directory with Windows-proof cleanup. Most tests pass a snippet of Meson language code into one of the assertion helpers. The helper writes a minimal `project('failure test', 'c', 'cpp')`, optionally adds languages as non-required, appends the snippet, forces `MESON_FORCE_BACKTRACE`, and runs `BasePlatformTests.init()` in-process so the real `MesonException` message can be asserted instead of only observing a subprocess failure.

The dependency tests exercise invalid keyword types, invalid methods, missing config tools, optional dependency output, no-pkg-config cache paths, Boost and wxWidgets argument validation, and dependency variable access on inappropriate dependency types. Other tests cover Objective-C compiler detection failure, subproject missing/disabled/invalid-wrap output, exception exit status from an external setup run, dictionary syntax validation, feature-new warnings tied to `meson_version`, subproject required semantics, assert/error/message/warning formatting, dependency override conflicts, and compiler-cache environment validation.

## Dependencies

The file uses `subprocess`, `tempfile`, `os`, `shutil`, `unittest`, typing, and `contextmanager`. Meson dependencies include platform and filesystem helpers from `mesonlib`, Objective-C compiler detection, `EnvironmentException`, `MesonException`, and `ExternalProgram`. It uses `get_fake_env` from `run_tests`, `BasePlatformTests`, and helper decorators such as `skipIfNoPkgconfigDep`.

## Integration Points

The tests integrate with Meson's interpreter, dependency resolver, feature warning machinery, subproject handling, wrap-file parsing, compiler detection, command-line setup path, and output logging. They rely on `BasePlatformTests.init(inprocess=True)` for precise exception checking, and they use selected static test case directories for subproject and exit-status scenarios.

## Risks

The suite asserts detailed diagnostic text and regexes, so message wording changes can break tests even when behavior is correct. Some tests depend on host tools being present or absent, and several skip when a tool such as `sdl2-config`, `gnustep-config`, or wx config tools exists. Monkey-patching global discovery functions in `no_pkgconfig()` must be restored correctly to avoid contaminating later tests. Because generated projects always start with C and C++, missing host compilers could affect unrelated failure checks.

## Test/Build Signals

Signals include expected `MesonException` messages, setup output regex matches or non-matches, skip behavior controlled by host tool availability, external setup process exit status `2` for Python exceptions, and cleanup of temporary files such as a stray wrap file. These tests generally stop at configure-time behavior rather than building targets.
