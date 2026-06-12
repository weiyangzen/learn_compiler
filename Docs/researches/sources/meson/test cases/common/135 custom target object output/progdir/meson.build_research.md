# Research: sources/meson/test cases/common/135 custom target object output/progdir/meson.build

## Purpose
Meson build definition for the fixture directory `sources/meson/test cases/common/135 custom target object output/progdir`. It configures a focused project-test scenario used by Meson project tests.

Source size: 41 bytes. Parent fixture/directory: `sources/meson/test cases/common/135 custom target object output/progdir`.

## Important APIs/Data Structures
- `executable()` defines executable targets.

## Control Flow
- Targets are declared from local or generated sources and then optionally linked into tests.

## Dependencies
- Meson interpreter, local source files, and any sibling meson.build files referenced here.

## Integration Points
- Loaded by run_project_tests.py as part of `sources/meson/test cases/common/135 custom target object output/progdir`.
- Its targets and tests are surfaced through Meson configure/build/test phases.

## Risks
- Because it is a fixture, small changes can invalidate expected harness behavior even when the file appears declarative.

## Test/Build Signals
- The encompassing project test passes when configure/build/test phases for this fixture complete as expected.
