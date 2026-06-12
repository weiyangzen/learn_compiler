# Research: sources/meson/test cases/unit/98 install all targets/meson.build

## Purpose
- Defines build logic for a Meson unit-test fixture at `sources/meson/test cases/unit/98 install all targets`.
- It declares targets: static_library `static`, executable `app`, executable `app-otherdir`, shared_library `shared`, both_libraries `both`, shared_library `versioned_shared`, both_libraries `bothcustom`.

## Important APIs/Data Structures
- Meson DSL calls used here: `project`, `subproject`, `subdir`, `configure_file`, `get_option`, `install_data`, `custom_target`, `install_headers`, `static_library`, `install_emptydir`, `install_subdir`, `executable`, `shared_library`, `both_libraries`, `meson.add_install_script`.
- Build targets: `static` via `static_library`, `app` via `executable`, `app-otherdir` via `executable`, `shared` via `shared_library`, `both` via `both_libraries`, `versioned_shared` via `shared_library`, `bothcustom` via `both_libraries`.
- Options read: `datadir`, `datadir`, `datadir`, `includedir`, `includedir`, `includedir`, `includedir`, `includedir`, `includedir`, `datadir`, `datadir`, `datadir`, `datadir`, `datadir`, `datadir`, `includedir`, `datadir`.

## Control Flow
- Meson evaluates this file during configure, then target/test declarations become backend metadata for compile, link, install, or test phases.
- Subdirectory/subproject handoff: `subdir`, `subproject`.
- Runtime behavior is expressed through configured targets or helper calls rather than direct program flow.

## Dependencies
- External dependencies: none detected via `dependency()`.
- Referenced local inputs: `foo-notag.h`, `bar-notag.txt`, `out1-notag.txt`, `out2-notag.txt`, `script.py`, `foo1-devel.h`, `bar-devel.h`, `foo2-devel.h`, `lib.c`, `ct-header1.h`, `ct-header2.h`, `ct-header3.h`, `main.c`, `bar-custom.txt`, `foo-custom.h`, `out1-custom.txt`.
- No Meson module import is obvious from this file alone.

## Integration Points
- Integrated by Meson test discovery through the listed path `sources/meson/test cases/unit/98 install all targets/meson.build`.
- Outputs from this file are consumed by generated backend build files and, when tests are present, by `meson test` selection/filtering.
- Subproject boundary behavior is part of this fixture.

## Risks
- Small Meson fixture changes can alter configure-time assertions, target names, dependency lookup order, or test selection semantics.
- Path literals with spaces and platform-specific cases need preservation because the surrounding test suite intentionally exercises edge cases.
- Option-dependent behavior may regress if defaults or command-line overrides change.

## Test/Build Signals
- Configure/build signal: successful Meson setup should parse this DSL and generate backend metadata without unexpected warnings/errors.
- Test signal is indirect: compile/link/install/introspection behavior from this fixture should match harness expectations.
- Source size signal: 116 lines in the listed source file.
