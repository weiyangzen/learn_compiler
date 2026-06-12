# Research: sources/meson/test cases/common/130 include order/sub1/meson.build

## Purpose
Meson build definition for the fixture directory `sources/meson/test cases/common/130 include order/sub1`. It configures a focused project-test scenario used by Meson project tests.

Source size: 159 bytes. Parent fixture/directory: `sources/meson/test cases/common/130 include order/sub1`.

## Important APIs/Data Structures
- `include_directories()` declares include search paths.
- `shared_library()` defines shared library targets.
- `declare_dependency()` participates in Meson configure/build logic.

## Control Flow
- Targets are declared from local or generated sources and then optionally linked into tests.

## Dependencies
- External or fallback dependency resolution through dependency().

## Integration Points
- Loaded by run_project_tests.py as part of `sources/meson/test cases/common/130 include order/sub1`.
- Its targets and tests are surfaced through Meson configure/build/test phases.

## Risks
- Because it is a fixture, small changes can invalidate expected harness behavior even when the file appears declarative.

## Test/Build Signals
- The encompassing project test passes when configure/build/test phases for this fixture complete as expected.
