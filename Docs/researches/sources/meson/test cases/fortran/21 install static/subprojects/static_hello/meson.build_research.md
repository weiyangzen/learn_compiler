# Research: sources/meson/test cases/fortran/21 install static/subprojects/static_hello/meson.build

## Purpose
Defines a Fortran language support test for `21 install static`. project name `static-hello`. target fixture(s) `static_hello`.

## Important APIs/Data Structures
Meson call surface: `project`, `configure_file`, `static_library`, `declare_dependency`. Local variables/data objects: `staticlibsource`, `static_hello_lib`, `static_hello_dep`. Project language declaration(s): `fortran`. Declared target name(s): `static_hello`.

## Control Flow
Evaluation starts at `project()` so Meson initializes language compilers and default options. Dependency/tool discovery covers dependency calls `link_with: static_hello_lib`, module imports none visible, and programs none visible. Target declarations create the build graph nodes that later compile, link, generate, install, or feed tests.

## Dependencies
external dependency lookup(s): `link_with: static_hello_lib`.

## Integration Points
Integrates with the Meson test suite as the build definition for `21 install static` in the `fortran` area. Companion source, option, and `test.json` files in the same directory provide compile inputs and harness expectations.

## Risks
The main risks are argument validation drift, platform-specific dependency availability, and changes in Meson interpreter semantics that could turn an expected failure into a skip or an unexpected pass.

## Test/Build Signals
Configure-time signal comes from Meson parsing this file and producing the expected case outcome. Build/test signal comes from declared target(s) `static_hello` and registered test(s) none visible.
