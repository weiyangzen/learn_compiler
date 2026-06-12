# Research: sources/meson/test cases/common/130 include order/sub2/meson.build

## Purpose
Meson build definition for the fixture directory `sources/meson/test cases/common/130 include order/sub2`. It configures a focused project-test scenario used by Meson project tests.

Source size: 84 bytes. Parent fixture/directory: `sources/meson/test cases/common/130 include order/sub2`.

## Important APIs/Data Structures
- `include_directories()` declares include search paths.
- `declare_dependency()` participates in Meson configure/build logic.

## Control Flow
- The file is evaluated declaratively by Meson during configure; its effect is the presence or absence of declared targets/options.

## Dependencies
- External or fallback dependency resolution through dependency().

## Integration Points
- Loaded by run_project_tests.py as part of `sources/meson/test cases/common/130 include order/sub2`.
- Its targets and tests are surfaced through Meson configure/build/test phases.

## Risks
- Because it is a fixture, small changes can invalidate expected harness behavior even when the file appears declarative.

## Test/Build Signals
- The encompassing project test passes when configure/build/test phases for this fixture complete as expected.
