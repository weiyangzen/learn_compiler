# Research: sources/meson/test cases/common/130 include order/meson.build

## Purpose
Meson build definition for the fixture directory `sources/meson/test cases/common/130 include order`. It configures a focused project-test scenario used by Meson project tests.

Source size: 1404 bytes. Parent fixture/directory: `sources/meson/test cases/common/130 include order`.

## Important APIs/Data Structures
- `subdir()` participates in Meson configure/build logic.
- `executable()` defines executable targets.
- `test()` registers Meson test cases.
- `include_directories()` declares include search paths.
- `project()` declares a Meson project and its enabled languages.

## Control Flow
- Configure starts by declaring the project and enabled languages/options.
- Control transfers into nested meson.build files through subdir() calls.
- Targets are declared from local or generated sources and then optionally linked into tests.
- Configured executables are registered with Meson test() for runtime validation.

## Dependencies
- Meson interpreter, local source files, and any sibling meson.build files referenced here.

## Integration Points
- Loaded by run_project_tests.py as part of `sources/meson/test cases/common/130 include order`.
- Its targets and tests are surfaced through Meson configure/build/test phases.

## Risks
- Subproject dependency names and generated CMake target mapping are integration-sensitive.

## Test/Build Signals
- Meson test registration provides runtime pass/fail signal.
- The encompassing project test passes when configure/build/test phases for this fixture complete as expected.
