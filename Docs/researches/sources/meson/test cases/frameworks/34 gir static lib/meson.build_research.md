# Research: sources/meson/test cases/frameworks/34 gir static lib/meson.build

## Purpose
Defines a framework dependency integration test for `34 gir static lib`. project name `gobject-introspection-static-helper`.

## Important APIs/Data Structures
Meson call surface: `project`, `find_program`, `found`, `error`, `dependency`, `version`, `version_compare`, `import`, `subdir`. Local variables/data objects: `gir`, `gobject_introspection`, `gnome`, `gobj`. Project language declaration(s): `c`.

## Control Flow
Evaluation starts at `project()` so Meson initializes language compilers and default options. It then descends into subdir(s) `statichelper`, `subdir/gir` to extend the fixture. Dependency/tool discovery covers dependency calls `gobject-introspection-1.0`, `gobject-2.0`, module imports `gnome`, and programs `g-ir-scanner`. The negative path is explicit through `error()` message(s): `MESON_SKIP_TEST g-ir-scanner not found.`, `MESON_SKIP_TEST gobject-introspection is too old to support static libraries`. Conditionals and loops vary the graph by options, host platform, dependency availability, or compiler identity.

## Dependencies
external dependency lookup(s): `gobject-introspection-1.0`, `gobject-2.0`; Meson module(s): `gnome`; helper program(s): `g-ir-scanner`; subdirectory fixtures: `statichelper`, `subdir/gir`.

## Integration Points
Integrates with the Meson test suite as the build definition for `34 gir static lib` in the `frameworks` area. Companion source, option, and `test.json` files in the same directory provide compile inputs and harness expectations.

## Risks
The main risks are argument validation drift, platform-specific dependency availability, and changes in Meson interpreter semantics that could turn an expected failure into a skip or an unexpected pass.

## Test/Build Signals
Configure-time signal comes from Meson parsing this file and producing the expected case outcome. Build/test signal comes from declared target(s) none visible and registered test(s) none visible.
