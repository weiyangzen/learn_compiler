# Research: sources/meson/test cases/unit/87 run native test/meson.build

## Purpose
- Defines build logic for a Meson unit-test fixture at `sources/meson/test cases/unit/87 run native test`.
- It declares targets: executable `target_exe`, executable `native_exe`.
- It registers tests: `native_exe`.

## Important APIs/Data Structures
- Meson DSL calls used here: `project`, `executable`, `test`.
- Build targets: `target_exe` via `executable`, `native_exe` via `executable`.
- Options read: none detected.

## Control Flow
- Meson evaluates this file during configure, then target/test declarations become backend metadata for compile, link, install, or test phases.
- No explicit subdir/subproject transition is declared in this file.
- Test registration flow centers on: `native_exe`.

## Dependencies
- External dependencies: none detected via `dependency()`.
- Referenced local inputs: `main.c`.
- No Meson module import is obvious from this file alone.

## Integration Points
- Integrated by Meson test discovery through the listed path `sources/meson/test cases/unit/87 run native test/meson.build`.
- Outputs from this file are consumed by generated backend build files and, when tests are present, by `meson test` selection/filtering.
- This file participates at its current project directory scope.

## Risks
- Small Meson fixture changes can alter configure-time assertions, target names, dependency lookup order, or test selection semantics.
- Path literals with spaces and platform-specific cases need preservation because the surrounding test suite intentionally exercises edge cases.
- Risk is mainly in preserving exact declaration order and literal arguments.

## Test/Build Signals
- Configure/build signal: successful Meson setup should parse this DSL and generate backend metadata without unexpected warnings/errors.
- Test signal: `meson test` should see registered tests `native_exe`.
- Source size signal: 6 lines in the listed source file.
