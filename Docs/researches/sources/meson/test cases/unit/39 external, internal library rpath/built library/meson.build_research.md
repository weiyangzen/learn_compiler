# Research: sources/meson/test cases/unit/39 external, internal library rpath/built library/meson.build

## Purpose
- Defines build logic for a Meson unit-test fixture at `sources/meson/test cases/unit/39 external, internal library rpath/built library`.
- It declares targets: shared_library `bar_built`, executable `prog`, executable `prog`.
- It registers tests: `testprog`, `testprog`.

## Important APIs/Data Structures
- Meson DSL calls used here: `project`, `meson.get_compiler`, `import`, `dependency`, `shared_library`, `executable`, `test`, `get_option`.
- Build targets: `bar_built` via `shared_library`, `prog` via `executable`, `prog` via `executable`.
- Options read: `libdir`.

## Control Flow
- Meson evaluates this file during configure, then target/test declarations become backend metadata for compile, link, install, or test phases.
- No explicit subdir/subproject transition is declared in this file.
- Test registration flow centers on: `testprog`, `testprog`.

## Dependencies
- External dependencies: `faa_pkg`.
- Referenced local inputs: `foo.py`, `bar.c`, `prog.c`.
- Imports/modules are present in calls such as `import`.

## Integration Points
- Integrated by Meson test discovery through the listed path `sources/meson/test cases/unit/39 external, internal library rpath/built library/meson.build`.
- Outputs from this file are consumed by generated backend build files and, when tests are present, by `meson test` selection/filtering.
- This file participates at its current project directory scope.

## Risks
- Small Meson fixture changes can alter configure-time assertions, target names, dependency lookup order, or test selection semantics.
- Path literals with spaces and platform-specific cases need preservation because the surrounding test suite intentionally exercises edge cases.
- Option-dependent behavior may regress if defaults or command-line overrides change.

## Test/Build Signals
- Configure/build signal: successful Meson setup should parse this DSL and generate backend metadata without unexpected warnings/errors.
- Test signal: `meson test` should see registered tests `testprog`, `testprog`.
- Source size signal: 28 lines in the listed source file.
