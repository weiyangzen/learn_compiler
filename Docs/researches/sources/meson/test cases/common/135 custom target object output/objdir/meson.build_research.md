# Research: sources/meson/test cases/common/135 custom target object output/objdir/meson.build

## Purpose
Meson build definition for the fixture directory `sources/meson/test cases/common/135 custom target object output/objdir`. It configures a focused project-test scenario used by Meson project tests.

Source size: 161 bytes. Parent fixture/directory: `sources/meson/test cases/common/135 custom target object output/objdir`.

## Important APIs/Data Structures
- `custom_target()` declares generated outputs or custom build steps.

## Control Flow
- The file is evaluated declaratively by Meson during configure; its effect is the presence or absence of declared targets/options.

## Dependencies
- Generated-file helpers and command outputs in the build directory.

## Integration Points
- Loaded by run_project_tests.py as part of `sources/meson/test cases/common/135 custom target object output/objdir`.
- Its targets and tests are surfaced through Meson configure/build/test phases.

## Risks
- Generated outputs can introduce ordering or path issues, especially with spaces in fixture paths.

## Test/Build Signals
- The encompassing project test passes when configure/build/test phases for this fixture complete as expected.
