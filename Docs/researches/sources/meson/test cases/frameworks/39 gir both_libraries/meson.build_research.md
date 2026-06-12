# Research: sources/meson/test cases/frameworks/39 gir both_libraries/meson.build

## Purpose
Defines a framework dependency integration test for `39 gir both_libraries`. project name `gir both libraries`. target fixture(s) `foo`, `bar`.

## Important APIs/Data Structures
Meson call surface: `project`, `dependency`, `found`, `error`, `system`, `import`, `gst_init`, `both_libraries`, `generate_gir`, `declare_dependency`, `foo_func`. Local variables/data objects: `gir`, `gnome`, `libfoo`, `foo_gir`, `foo_dep`, `libbar`. Declared target name(s): `foo`, `bar`.

## Control Flow
Evaluation starts at `project()` so Meson initializes language compilers and default options. Dependency/tool discovery covers dependency calls `gobject-introspection-1.0`, `link_with: libfoo`, module imports `gnome`, and programs none visible. Target declarations create the build graph nodes that later compile, link, generate, install, or feed tests. The negative path is explicit through `error()` message(s): `MESON_SKIP_TEST gobject-introspection not found.`, `MESON_SKIP_TEST g-ir-scanner is broken on cygwin.`. Conditionals and loops vary the graph by options, host platform, dependency availability, or compiler identity.

## Dependencies
external dependency lookup(s): `gobject-introspection-1.0`, `link_with: libfoo`; Meson module(s): `gnome`.

## Integration Points
Integrates with the Meson test suite as the build definition for `39 gir both_libraries` in the `frameworks` area. Companion source, option, and `test.json` files in the same directory provide compile inputs and harness expectations.

## Risks
The main risks are argument validation drift, platform-specific dependency availability, and changes in Meson interpreter semantics that could turn an expected failure into a skip or an unexpected pass.

## Test/Build Signals
Configure-time signal comes from Meson parsing this file and producing the expected case outcome. Build/test signal comes from declared target(s) `foo`, `bar` and registered test(s) none visible.
