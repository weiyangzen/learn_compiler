# Research: sources/meson/test cases/fortran/21 install static/meson.build

## Purpose
Defines a Fortran language support test for `21 install static`. project name `try-static-subproject-dependency`. target fixture(s) `mainstatic`, `main_exe`.

## Important APIs/Data Structures
Meson call surface: `codepath`, `ext`, `project`, `dependency`, `configure_file`, `library`, `declare_dependency`, `executable`, `test`. Local variables/data objects: `static_dep`, `mainsrc`, `main_lib`, `main_dep`, `main_exe`. Project language declaration(s): `fortran`. Declared target name(s): `mainstatic`, `main_exe`.

## Control Flow
Evaluation starts at `project()` so Meson initializes language compilers and default options. Dependency/tool discovery covers dependency calls `static_hello`, `link_with: main_lib`, module imports none visible, and programs none visible. Target declarations create the build graph nodes that later compile, link, generate, install, or feed tests. `test()` registers executable or script checks: `static_subproject_test`.

## Dependencies
external dependency lookup(s): `static_hello`, `link_with: main_lib`.

## Integration Points
Integrates with the Meson test suite as the build definition for `21 install static` in the `fortran` area. Companion source, option, and `test.json` files in the same directory provide compile inputs and harness expectations.

## Risks
The main risks are argument validation drift, platform-specific dependency availability, and changes in Meson interpreter semantics that could turn an expected failure into a skip or an unexpected pass.

## Test/Build Signals
Configure-time signal comes from Meson parsing this file and producing the expected case outcome. Build/test signal comes from declared target(s) `mainstatic`, `main_exe` and registered test(s) `static_subproject_test`.
