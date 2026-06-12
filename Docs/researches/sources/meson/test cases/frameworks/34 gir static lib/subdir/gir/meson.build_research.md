# Research: sources/meson/test cases/frameworks/34 gir static lib/subdir/gir/meson.build

## Purpose
Defines a framework dependency integration test for `34 gir static lib`. target fixture(s) `girlib`, `girprog`.

## Important APIs/Data Structures
Meson call surface: `shared_library`, `executable`, `generate_gir`, `test`. Local variables/data objects: `libsources`, `girlib`, `girexe`. Declared target name(s): `girlib`, `girprog`.

## Control Flow
Target declarations create the build graph nodes that later compile, link, generate, install, or feed tests. `test()` registers executable or script checks: `gobject introspection/subproject/c`.

## Dependencies
the Meson interpreter, declared source files, and any compiler implied by `project()`.

## Integration Points
Integrates with the Meson test suite as the build definition for `34 gir static lib` in the `frameworks` area. Companion source, option, and `test.json` files in the same directory provide compile inputs and harness expectations.

## Risks
The main risks are argument validation drift, platform-specific dependency availability, and changes in Meson interpreter semantics that could turn an expected failure into a skip or an unexpected pass.

## Test/Build Signals
Configure-time signal comes from Meson parsing this file and producing the expected case outcome. Build/test signal comes from declared target(s) `girlib`, `girprog` and registered test(s) `gobject introspection/subproject/c`.
