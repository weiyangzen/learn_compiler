# Research: sources/meson/test cases/frameworks/11 gir subproject/meson.build

## Purpose
Defines a framework dependency integration test for `11 gir subproject`. project name `gobject-introspection-with-subproject`.

## Important APIs/Data Structures
Meson call surface: `project`, `find_program`, `found`, `error`, `import`, `find_python`, `run_command`, `returncode`, `dependency`, `add_global_arguments`, `subdir`. Local variables/data objects: `gir`, `python3`, `py3`, `gnome`, `gobj`, `meson_gir`. Project language declaration(s): `c`.

## Control Flow
Evaluation starts at `project()` so Meson initializes language compilers and default options. It then descends into subdir(s) `gir` to extend the fixture. Dependency/tool discovery covers dependency calls `gobject-2.0`, `meson-gir`, module imports `python3`, `gnome`, and programs `g-ir-scanner`. The negative path is explicit through `error()` message(s): `MESON_SKIP_TEST g-ir-scanner not found.`, `MESON_SKIP_TEST python3-gi not found`. Conditionals and loops vary the graph by options, host platform, dependency availability, or compiler identity.

## Dependencies
external dependency lookup(s): `gobject-2.0`, `meson-gir`; Meson module(s): `python3`, `gnome`; helper program(s): `g-ir-scanner`; subdirectory fixtures: `gir`.

## Integration Points
Integrates with the Meson test suite as the build definition for `11 gir subproject` in the `frameworks` area. Companion source, option, and `test.json` files in the same directory provide compile inputs and harness expectations.

## Risks
The main risks are argument validation drift, platform-specific dependency availability, and changes in Meson interpreter semantics that could turn an expected failure into a skip or an unexpected pass.

## Test/Build Signals
Configure-time signal comes from Meson parsing this file and producing the expected case outcome. Build/test signal comes from declared target(s) none visible and registered test(s) none visible.
