# Research: sources/meson/test cases/failing/61 subproj different versions/meson.build

## Purpose
Defines a negative Meson configuration test for `61 subproj different versions`. project name `super`. The surrounding harness expects configuration to fail. target fixture(s) `main`.

## Important APIs/Data Structures
Meson call surface: `project`, `dependency`, `executable`, `files`. Local variables/data objects: `a_dep`, `b_dep`, `main`. Project language declaration(s): `c`. Declared target name(s): `main`.

## Control Flow
Evaluation starts at `project()` so Meson initializes language compilers and default options. Dependency/tool discovery covers dependency calls `a`, `b`, module imports none visible, and programs none visible. Target declarations create the build graph nodes that later compile, link, generate, install, or feed tests.

## Dependencies
external dependency lookup(s): `a`, `b`.

## Integration Points
Integrates with the Meson test suite as the build definition for `61 subproj different versions` in the `failing` area. Companion source, option, and `test.json` files in the same directory provide compile inputs and harness expectations.

## Risks
The main risks are argument validation drift, platform-specific dependency availability, and changes in Meson interpreter semantics that could turn an expected failure into a skip or an unexpected pass.

## Test/Build Signals
Configure-time signal comes from Meson parsing this file and producing the expected case outcome. Build/test signal comes from declared target(s) `main` and registered test(s) none visible.
