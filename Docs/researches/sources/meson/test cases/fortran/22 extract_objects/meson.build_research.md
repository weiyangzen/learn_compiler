# Research: sources/meson/test cases/fortran/22 extract_objects/meson.build

## Purpose
Defines a Fortran language support test for `22 extract_objects`. project name `test_project`. target fixture(s) `foo`, `final`.

## Important APIs/Data Structures
Meson call surface: `project`, `get_option`, `error`, `static_library`, `extract_objects`, `library`. Local variables/data objects: `libfoo`, `foo1_object`, `libfinal`. Project language declaration(s): `fortran`. Declared target name(s): `foo`, `final`. Build option reads: `unity`.

## Control Flow
Evaluation starts at `project()` so Meson initializes language compilers and default options. Target declarations create the build graph nodes that later compile, link, generate, install, or feed tests. The negative path is explicit through `error()` message(s): `MESON_SKIP_TEST: extract_objects does not work in unity builds`. Conditionals and loops vary the graph by options, host platform, dependency availability, or compiler identity.

## Dependencies
the Meson interpreter, declared source files, and any compiler implied by `project()`.

## Integration Points
Integrates with the Meson test suite as the build definition for `22 extract_objects` in the `fortran` area. Companion source, option, and `test.json` files in the same directory provide compile inputs and harness expectations.

## Risks
The main risks are argument validation drift, platform-specific dependency availability, and changes in Meson interpreter semantics that could turn an expected failure into a skip or an unexpected pass.

## Test/Build Signals
Configure-time signal comes from Meson parsing this file and producing the expected case outcome. Build/test signal comes from declared target(s) `foo`, `final` and registered test(s) none visible.
