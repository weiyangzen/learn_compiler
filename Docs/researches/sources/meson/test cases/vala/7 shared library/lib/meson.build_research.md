# Research: sources/meson/test cases/vala/7 shared library/lib/meson.build

## Purpose
- Defines build logic for a Meson Vala integration-test fixture at `sources/meson/test cases/vala/7 shared library/lib`.
- It declares targets: shared_library `valalib`, shared_library `installed_vala_lib`, shared_library `installed_vala_all`, shared_library `installed_vala_custom`, shared_library `installed_vala_all_nolib`, shared_library `installed_vala_onlyh`, shared_library `installed_vala_onlyvapi`.

## Important APIs/Data Structures
- Meson DSL calls used here: `get_option`, `shared_library`, `import`.
- Build targets: `valalib` via `shared_library`, `installed_vala_lib` via `shared_library`, `installed_vala_all` via `shared_library`, `installed_vala_custom` via `shared_library`, `installed_vala_all_nolib` via `shared_library`, `installed_vala_onlyh` via `shared_library`, `installed_vala_onlyvapi` via `shared_library`.
- Options read: `unity`, `prefix`, `includedir`, `datadir`, `includedir`, `datadir`.

## Control Flow
- Meson evaluates this file during configure, then target/test declarations become backend metadata for compile, link, install, or test phases.
- No explicit subdir/subproject transition is declared in this file.
- Runtime behavior is expressed through configured targets or helper calls rather than direct program flow.

## Dependencies
- External dependencies: none detected via `dependency()`.
- Referenced local inputs: `mylib.h`, `mylib.vala`, `source.py`.
- Imports/modules are present in calls such as `import`.

## Integration Points
- Integrated by Meson test discovery through the listed path `sources/meson/test cases/vala/7 shared library/lib/meson.build`.
- Outputs from this file are consumed by generated backend build files and, when tests are present, by `meson test` selection/filtering.
- This file participates at its current project directory scope.

## Risks
- Small Meson fixture changes can alter configure-time assertions, target names, dependency lookup order, or test selection semantics.
- Path literals with spaces and platform-specific cases need preservation because the surrounding test suite intentionally exercises edge cases.
- Option-dependent behavior may regress if defaults or command-line overrides change.

## Test/Build Signals
- Configure/build signal: successful Meson setup should parse this DSL and generate backend metadata without unexpected warnings/errors.
- Test signal is indirect: compile/link/install/introspection behavior from this fixture should match harness expectations.
- Source size signal: 48 lines in the listed source file.
