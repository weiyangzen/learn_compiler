# Research: sources/meson/test cases/unit/66 static link/lib/meson.build

## Purpose
- Defines build logic for a Meson unit-test fixture at `sources/meson/test cases/unit/66 static link/lib`.
- It declares targets: static_library `func1`, static_library `func2`, static_library `func3`, static_library `func4`, static_library `func5`, both_libraries `func6`, static_library `func7`, static_library `func8`, ...

## Important APIs/Data Structures
- Meson DSL calls used here: `project`, `import`, `static_library`, `both_libraries`, `pkg.generate`, `shared_library`.
- Build targets: `func1` via `static_library`, `func2` via `static_library`, `func3` via `static_library`, `func4` via `static_library`, `func5` via `static_library`, `func6` via `both_libraries`, `func7` via `static_library`, `func8` via `static_library`, `func9_linkwith` via `static_library`, `func9_linkwhole` via `static_library`, `func10` via `static_library`, `func11` via `static_library`, `func12` via `static_library`, `func13` via `shared_library`, `func14` via `static_library`, `func15` via `static_library`, `func16` via `static_library`, `func17` via `static_library`, `func18` via `static_library`, `func19` via `static_library`, `func19-shared` via `shared_library`.
- Options read: none detected.

## Control Flow
- Meson evaluates this file during configure, then target/test declarations become backend metadata for compile, link, install, or test phases.
- No explicit subdir/subproject transition is declared in this file.
- Runtime behavior is expressed through configured targets or helper calls rather than direct program flow.

## Dependencies
- External dependencies: none detected via `dependency()`.
- Referenced local inputs: `func1.c`, `func2.c`, `func3.c`, `func4.c`, `func5.c`, `func6.c`, `func7.c`, `func8.c`, `func9.c`, `func10.c`, `func11.c`, `func12.c`, `func14.c`, `func15.c`, `func16.c`, `func17.c`.
- Imports/modules are present in calls such as `import`.

## Integration Points
- Integrated by Meson test discovery through the listed path `sources/meson/test cases/unit/66 static link/lib/meson.build`.
- Outputs from this file are consumed by generated backend build files and, when tests are present, by `meson test` selection/filtering.
- This file participates at its current project directory scope.

## Risks
- Small Meson fixture changes can alter configure-time assertions, target names, dependency lookup order, or test selection semantics.
- Path literals with spaces and platform-specific cases need preservation because the surrounding test suite intentionally exercises edge cases.
- Risk is mainly in preserving exact declaration order and literal arguments.

## Test/Build Signals
- Configure/build signal: successful Meson setup should parse this DSL and generate backend metadata without unexpected warnings/errors.
- Test signal is indirect: compile/link/install/introspection behavior from this fixture should match harness expectations.
- Source size signal: 80 lines in the listed source file.
