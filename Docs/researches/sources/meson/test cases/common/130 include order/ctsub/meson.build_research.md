# Research: sources/meson/test cases/common/130 include order/ctsub/meson.build

## Purpose
Meson build definition for the fixture directory `sources/meson/test cases/common/130 include order/ctsub`. It configures a focused project-test scenario used by Meson project tests.

Source size: 399 bytes. Parent fixture/directory: `sources/meson/test cases/common/130 include order/ctsub`.

## Important APIs/Data Structures
- `find_program()` locates external tools.
- `configure_file()` generates or copies configured files.
- `custom_target()` declares generated outputs or custom build steps.

## Control Flow
- The file is evaluated declaratively by Meson during configure; its effect is the presence or absence of declared targets/options.

## Dependencies
- External tools located by find_program().
- Generated-file helpers and command outputs in the build directory.

## Integration Points
- Loaded by run_project_tests.py as part of `sources/meson/test cases/common/130 include order/ctsub`.
- Its targets and tests are surfaced through Meson configure/build/test phases.

## Risks
- Generated outputs can introduce ordering or path issues, especially with spaces in fixture paths.

## Test/Build Signals
- The encompassing project test passes when configure/build/test phases for this fixture complete as expected.
