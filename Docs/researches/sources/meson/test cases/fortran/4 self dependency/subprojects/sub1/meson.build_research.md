# Research: sources/meson/test cases/fortran/4 self dependency/subprojects/sub1/meson.build

## Purpose
Defines a Fortran language support test for `4 self dependency`. project name `subproject self-def`. target fixture(s) `subself`.

## Important APIs/Data Structures
Meson call surface: `project`, `library`. Local variables/data objects: none visible. Declared target name(s): `subself`.

## Control Flow
Evaluation starts at `project()` so Meson initializes language compilers and default options. Target declarations create the build graph nodes that later compile, link, generate, install, or feed tests.

## Dependencies
the Meson interpreter, declared source files, and any compiler implied by `project()`.

## Integration Points
Integrates with the Meson test suite as the build definition for `4 self dependency` in the `fortran` area. Companion source, option, and `test.json` files in the same directory provide compile inputs and harness expectations.

## Risks
The main risks are argument validation drift, platform-specific dependency availability, and changes in Meson interpreter semantics that could turn an expected failure into a skip or an unexpected pass.

## Test/Build Signals
Configure-time signal comes from Meson parsing this file and producing the expected case outcome. Build/test signal comes from declared target(s) `subself` and registered test(s) none visible.
