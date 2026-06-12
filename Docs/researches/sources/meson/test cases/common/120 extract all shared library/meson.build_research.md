# Research: sources/meson/test cases/common/120 extract all shared library/meson.build

## Purpose
Meson build definition for the fixture directory `sources/meson/test cases/common/120 extract all shared library`. It configures a focused project-test scenario used by Meson project tests.

Source size: 520 bytes. Parent fixture/directory: `sources/meson/test cases/common/120 extract all shared library`.

## Important APIs/Data Structures
- `static_library()` defines static library targets.
- `project()` declares a Meson project and its enabled languages.
- `error()` turns unsupported conditions into configure failures or skips.
- `shared_library()` defines shared library targets.
- `executable()` defines executable targets.
- `test()` registers Meson test cases.

## Control Flow
- Configure starts by declaring the project and enabled languages/options.
- Targets are declared from local or generated sources and then optionally linked into tests.
- Configured executables are registered with Meson test() for runtime validation.
- Configure-time assertions or MESON_SKIP_TEST errors guard unsupported environments and expected values.

## Dependencies
- Meson interpreter, local source files, and any sibling meson.build files referenced here.

## Integration Points
- Loaded by run_project_tests.py as part of `sources/meson/test cases/common/120 extract all shared library`.
- Its targets and tests are surfaced through Meson configure/build/test phases.

## Risks
- Skip conditions must stay accurate or CI will hide/trigger unsupported-platform failures.

## Test/Build Signals
- Meson test registration provides runtime pass/fail signal.
- The encompassing project test passes when configure/build/test phases for this fixture complete as expected.
