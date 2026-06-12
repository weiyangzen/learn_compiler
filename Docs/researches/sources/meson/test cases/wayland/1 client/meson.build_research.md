# Research: sources/meson/test cases/wayland/1 client/meson.build

## Purpose
- Defines build logic for a Meson Wayland module test fixture at `sources/meson/test cases/wayland/1 client`.
- It declares targets: executable `client`, executable `server`, executable `both`, executable `local`.
- It registers tests: `client`, `server`, `both`, `local`.

## Important APIs/Data Structures
- Meson DSL calls used here: `project`, `dependency`, `error`, `import`, `assert`, `executable`, `test`, `files`.
- Build targets: `client` via `executable`, `server` via `executable`, `both` via `executable`, `local` via `executable`.
- Options read: none detected.

## Control Flow
- Meson evaluates this file during configure, then target/test declarations become backend metadata for compile, link, install, or test phases.
- No explicit subdir/subproject transition is declared in this file.
- Test registration flow centers on: `client`, `server`, `both`, `local`.

## Dependencies
- External dependencies: `wayland-protocols`, `wayland-client`, `wayland-server`.
- Referenced local inputs: `xdg-shell-protocol.c`, `xdg-shell-client-protocol.h`, `client.c`, `presentation-time-protocol.c`, `presentation-time-server-protocol.h`, `server.c`, `viewporter-protocol.c`, `viewporter-client-protocol.h`, `viewporter-server-protocol.h`, `both.c`, `test-protocol.c`, `test-client-protocol.h`, `local.c`.
- Imports/modules are present in calls such as `import`.

## Integration Points
- Integrated by Meson test discovery through the listed path `sources/meson/test cases/wayland/1 client/meson.build`.
- Outputs from this file are consumed by generated backend build files and, when tests are present, by `meson test` selection/filtering.
- This file participates at its current project directory scope.

## Risks
- Small Meson fixture changes can alter configure-time assertions, target names, dependency lookup order, or test selection semantics.
- Path literals with spaces and platform-specific cases need preservation because the surrounding test suite intentionally exercises edge cases.
- Risk is mainly in preserving exact declaration order and literal arguments.

## Test/Build Signals
- Configure/build signal: successful Meson setup should parse this DSL and generate backend metadata without unexpected warnings/errors.
- Test signal: `meson test` should see registered tests `client`, `server`, `both`, `local`.
- Source size signal: 48 lines in the listed source file.
