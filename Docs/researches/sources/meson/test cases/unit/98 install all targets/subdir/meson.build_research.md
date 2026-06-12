# Research: sources/meson/test cases/unit/98 install all targets/subdir/meson.build

## Purpose
- Defines build logic for a Meson unit-test fixture at `sources/meson/test cases/unit/98 install all targets/subdir`.
- It declares targets: executable `app2`, both_libraries `both2`.

## Important APIs/Data Structures
- Meson DSL calls used here: `configure_file`, `get_option`, `custom_target`, `install_headers`, `install_data`, `executable`, `both_libraries`.
- Build targets: `app2` via `executable`, `both2` via `both_libraries`.
- Options read: `datadir`, `datadir`, `includedir`.

## Control Flow
- Meson evaluates this file during configure, then target/test declarations become backend metadata for compile, link, install, or test phases.
- No explicit subdir/subproject transition is declared in this file.
- Runtime behavior is expressed through configured targets or helper calls rather than direct program flow.

## Dependencies
- External dependencies: none detected via `dependency()`.
- Referenced local inputs: `foo2.h`, `out1.txt`, `out2.txt`, `script.py`, `foo3-devel.h`, `bar2-devel.h`, `main.c`, `lib.c`.
- No Meson module import is obvious from this file alone.

## Integration Points
- Integrated by Meson test discovery through the listed path `sources/meson/test cases/unit/98 install all targets/subdir/meson.build`.
- Outputs from this file are consumed by generated backend build files and, when tests are present, by `meson test` selection/filtering.
- This file participates at its current project directory scope.

## Risks
- Small Meson fixture changes can alter configure-time assertions, target names, dependency lookup order, or test selection semantics.
- Path literals with spaces and platform-specific cases need preservation because the surrounding test suite intentionally exercises edge cases.
- Option-dependent behavior may regress if defaults or command-line overrides change.

## Test/Build Signals
- Configure/build signal: successful Meson setup should parse this DSL and generate backend metadata without unexpected warnings/errors.
- Test signal is indirect: compile/link/install/introspection behavior from this fixture should match harness expectations.
- Source size signal: 21 lines in the listed source file.
