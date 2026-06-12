# Research: sources/meson/test cases/failing/36 has function external dependency/meson.build

## Purpose
Defines a negative Meson configuration test for `36 has function external dependency`. project name `has function ext dep`. The surrounding harness expects configuration to fail. target fixture(s) `mylib`.

## Important APIs/Data Structures
Meson call surface: `project`, `get_compiler`, `shared_library`, `declare_dependency`, `has_function`. Local variables/data objects: `cc`, `mylib`, `mylib_dep`. Declared target name(s): `mylib`.

## Control Flow
Evaluation starts at `project()` so Meson initializes language compilers and default options. Dependency/tool discovery covers dependency calls `link_with : mylib`, module imports none visible, and programs none visible. Target declarations create the build graph nodes that later compile, link, generate, install, or feed tests.

## Dependencies
external dependency lookup(s): `link_with : mylib`.

## Integration Points
Integrates with the Meson test suite as the build definition for `36 has function external dependency` in the `failing` area. Companion source, option, and `test.json` files in the same directory provide compile inputs and harness expectations.

## Risks
The main risks are argument validation drift, platform-specific dependency availability, and changes in Meson interpreter semantics that could turn an expected failure into a skip or an unexpected pass.

## Test/Build Signals
Configure-time signal comes from Meson parsing this file and producing the expected case outcome. Build/test signal comes from declared target(s) `mylib` and registered test(s) none visible.
