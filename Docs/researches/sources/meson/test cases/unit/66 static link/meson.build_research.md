# Research: sources/meson/test cases/unit/66 static link/meson.build

## Purpose
- Defines build logic for a Meson unit-test fixture at `sources/meson/test cases/unit/66 static link`.
- It declares targets: executable `test1`, executable `test2`, executable `test3-static`, executable `test3-shared`, executable `test4-linkwhole`, executable `test4-linkwith`, executable `test5`.
- It registers tests: `test1`, `test2`, `test3-static`, `test3-shared`, `test4-linkwhole`, `test4-linkwith`, `test5`.

## Important APIs/Data Structures
- Meson DSL calls used here: `project`, `meson.get_compiler`, `test`, `executable`, `dependency`.
- Build targets: `test1` via `executable`, `test2` via `executable`, `test3-static` via `executable`, `test3-shared` via `executable`, `test4-linkwhole` via `executable`, `test4-linkwith` via `executable`, `test5` via `executable`.
- Options read: none detected.

## Control Flow
- Meson evaluates this file during configure, then target/test declarations become backend metadata for compile, link, install, or test phases.
- No explicit subdir/subproject transition is declared in this file.
- Test registration flow centers on: `test1`, `test2`, `test3-static`, `test3-shared`, `test4-linkwhole`, `test4-linkwith`, `test5`.

## Dependencies
- External dependencies: `func6`, `func6`.
- Referenced local inputs: `test1.c`, `test2.c`, `test3.c`, `test4.c`, `test5.c`.
- No Meson module import is obvious from this file alone.

## Integration Points
- Integrated by Meson test discovery through the listed path `sources/meson/test cases/unit/66 static link/meson.build`.
- Outputs from this file are consumed by generated backend build files and, when tests are present, by `meson test` selection/filtering.
- This file participates at its current project directory scope.

## Risks
- Small Meson fixture changes can alter configure-time assertions, target names, dependency lookup order, or test selection semantics.
- Path literals with spaces and platform-specific cases need preservation because the surrounding test suite intentionally exercises edge cases.
- Risk is mainly in preserving exact declaration order and literal arguments.

## Test/Build Signals
- Configure/build signal: successful Meson setup should parse this DSL and generate backend metadata without unexpected warnings/errors.
- Test signal: `meson test` should see registered tests `test1`, `test2`, `test3-static`, `test3-shared`, `test4-linkwhole`, `test4-linkwith`, `test5`.
- Source size signal: 32 lines in the listed source file.
