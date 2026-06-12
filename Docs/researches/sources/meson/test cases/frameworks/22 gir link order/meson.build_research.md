# Research: sources/meson/test cases/frameworks/22 gir link order/meson.build

## Purpose
Defines a framework dependency integration test for `22 gir link order`. project name `gir link order`. target fixture(s) `sample`.

## Important APIs/Data Structures
Meson call surface: `project`, `dependency`, `found`, `find_program`, `error`, `import`, `subdir`, `shared_library`, `generate_gir`. Local variables/data objects: `gnome`, `glib`, `gobject`, `meson_sample_sources`, `meson_sample_lib`. Declared target name(s): `sample`.

## Control Flow
Evaluation starts at `project()` so Meson initializes language compilers and default options. It then descends into subdir(s) `get-prgname`, `fake-gthread` to extend the fixture. Dependency/tool discovery covers dependency calls `glib-2.0`, `gobject-2.0`, module imports `gnome`, and programs `g-ir-scanner`. Target declarations create the build graph nodes that later compile, link, generate, install, or feed tests. The negative path is explicit through `error()` message(s): `MESON_SKIP_TEST glib not found.`. Conditionals and loops vary the graph by options, host platform, dependency availability, or compiler identity.

## Dependencies
external dependency lookup(s): `glib-2.0`, `gobject-2.0`; Meson module(s): `gnome`; helper program(s): `g-ir-scanner`; subdirectory fixtures: `get-prgname`, `fake-gthread`.

## Integration Points
Integrates with the Meson test suite as the build definition for `22 gir link order` in the `frameworks` area. Companion source, option, and `test.json` files in the same directory provide compile inputs and harness expectations.

## Risks
The main risks are argument validation drift, platform-specific dependency availability, and changes in Meson interpreter semantics that could turn an expected failure into a skip or an unexpected pass.

## Test/Build Signals
Configure-time signal comes from Meson parsing this file and producing the expected case outcome. Build/test signal comes from declared target(s) `sample` and registered test(s) none visible.
