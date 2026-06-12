# Research: sources/meson/test cases/unit/35 dist script/subprojects/sub/meson.build

## Purpose
- Defines build logic for a Meson unit-test fixture at `sources/meson/test cases/unit/35 dist script/subprojects/sub`.
- It declares targets: executable `prog`.
- It registers tests: `dist version replacement`.

## Important APIs/Data Structures
- Meson DSL calls used here: `project`, `get_option`, `meson.add_dist_script`, `executable`, `find_program`, `test`, `meson.project_version`.
- Build targets: `prog` via `executable`.
- Options read: `broken_dist_script`.

## Control Flow
- Meson evaluates this file during configure, then target/test declarations become backend metadata for compile, link, install, or test phases.
- No explicit subdir/subproject transition is declared in this file.
- Test registration flow centers on: `dist version replacement`.

## Dependencies
- External dependencies: none detected via `dependency()`.
- Referenced local inputs: `dist-script.py`, `prog.c`, `version-test.py`.
- No Meson module import is obvious from this file alone.

## Integration Points
- Integrated by Meson test discovery through the listed path `sources/meson/test cases/unit/35 dist script/subprojects/sub/meson.build`.
- Outputs from this file are consumed by generated backend build files and, when tests are present, by `meson test` selection/filtering.
- Subproject boundary behavior is part of this fixture.

## Risks
- Small Meson fixture changes can alter configure-time assertions, target names, dependency lookup order, or test selection semantics.
- Path literals with spaces and platform-specific cases need preservation because the surrounding test suite intentionally exercises edge cases.
- Option-dependent behavior may regress if defaults or command-line overrides change.

## Test/Build Signals
- Configure/build signal: successful Meson setup should parse this DSL and generate backend metadata without unexpected warnings/errors.
- Test signal: `meson test` should see registered tests `dist version replacement`.
- Source size signal: 15 lines in the listed source file.
