# Research: sources/meson/test cases/windows/20 vs install static lib with generated obj deps/meson.build

## Purpose
- Defines build logic for a Meson Windows backend/platform test fixture at `sources/meson/test cases/windows/20 vs install static lib with generated obj deps`.
- It declares targets: static_library `static_lib`, both_libraries `both_lib`.

## Important APIs/Data Structures
- Meson DSL calls used here: `project`, `custom_target`, `files`, `static_library`, `both_libraries`.
- Build targets: `static_lib` via `static_library`, `both_lib` via `both_libraries`.
- Options read: none detected.

## Control Flow
- Meson evaluates this file during configure, then target/test declarations become backend metadata for compile, link, install, or test phases.
- No explicit subdir/subproject transition is declared in this file.
- Runtime behavior is expressed through configured targets or helper calls rather than direct program flow.

## Dependencies
- External dependencies: none detected via `dependency()`.
- Referenced local inputs: `generated.c`, `generated_source.c`, `copyfile.py`, `static_lib_source.c`, `both_lib_source.c`.
- No Meson module import is obvious from this file alone.

## Integration Points
- Integrated by Meson test discovery through the listed path `sources/meson/test cases/windows/20 vs install static lib with generated obj deps/meson.build`.
- Outputs from this file are consumed by generated backend build files and, when tests are present, by `meson test` selection/filtering.
- This file participates at its current project directory scope.

## Risks
- Small Meson fixture changes can alter configure-time assertions, target names, dependency lookup order, or test selection semantics.
- Path literals with spaces and platform-specific cases need preservation because the surrounding test suite intentionally exercises edge cases.
- Risk is mainly in preserving exact declaration order and literal arguments.

## Test/Build Signals
- Configure/build signal: successful Meson setup should parse this DSL and generate backend metadata without unexpected warnings/errors.
- Test signal is indirect: compile/link/install/introspection behavior from this fixture should match harness expectations.
- Source size signal: 20 lines in the listed source file.
