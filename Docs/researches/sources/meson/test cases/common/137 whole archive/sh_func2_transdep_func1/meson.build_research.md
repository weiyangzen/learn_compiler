# Research: sources/meson/test cases/common/137 whole archive/sh_func2_transdep_func1/meson.build

## Purpose
Meson build definition for the fixture directory `sources/meson/test cases/common/137 whole archive/sh_func2_transdep_func1`. It configures a focused project-test scenario used by Meson project tests.

Source size: 286 bytes. Parent fixture/directory: `sources/meson/test cases/common/137 whole archive/sh_func2_transdep_func1`.

## Important APIs/Data Structures
- `shared_library()` defines shared library targets.

## Control Flow
- Targets are declared from local or generated sources and then optionally linked into tests.

## Dependencies
- Meson interpreter, local source files, and any sibling meson.build files referenced here.

## Integration Points
- Loaded by run_project_tests.py as part of `sources/meson/test cases/common/137 whole archive/sh_func2_transdep_func1`.
- Its targets and tests are surfaced through Meson configure/build/test phases.

## Risks
- Because it is a fixture, small changes can invalidate expected harness behavior even when the file appears declarative.

## Test/Build Signals
- The encompassing project test passes when configure/build/test phases for this fixture complete as expected.
