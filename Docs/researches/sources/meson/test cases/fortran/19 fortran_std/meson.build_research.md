# Research: sources/meson/test cases/fortran/19 fortran_std/meson.build

## Purpose
Defines a Fortran language support test for `19 fortran_std`. project name `FortranStd`. target fixture(s) `stdnone`, `std_legacy`, `std_95`, `std_f2003`, and 2 more.

## Important APIs/Data Structures
Meson call surface: `project`, `get_compiler`, `executable`, `get_id`, `version`, `version_compare`. Local variables/data objects: `fc`. Project language declaration(s): `fortran`. Declared target name(s): `stdnone`, `std_legacy`, `std_95`, `std_f2003`, `std_f2008`, `std_f2018`.

## Control Flow
Evaluation starts at `project()` so Meson initializes language compilers and default options. Target declarations create the build graph nodes that later compile, link, generate, install, or feed tests. Conditionals and loops vary the graph by options, host platform, dependency availability, or compiler identity.

## Dependencies
the Meson interpreter, declared source files, and any compiler implied by `project()`.

## Integration Points
Integrates with the Meson test suite as the build definition for `19 fortran_std` in the `fortran` area. Companion source, option, and `test.json` files in the same directory provide compile inputs and harness expectations.

## Risks
The main risks are argument validation drift, platform-specific dependency availability, and changes in Meson interpreter semantics that could turn an expected failure into a skip or an unexpected pass.

## Test/Build Signals
Configure-time signal comes from Meson parsing this file and producing the expected case outcome. Build/test signal comes from declared target(s) `stdnone`, `std_legacy`, `std_95`, `std_f2003`, `std_f2008`, `std_f2018` and registered test(s) none visible.
