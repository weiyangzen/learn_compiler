# Research: sources/meson/test cases/failing/26 noprog use/meson.build

## Purpose
Defines a negative Meson configuration test for `26 noprog use`. project name `using not found exe`. The surrounding harness expects configuration to fail. target fixture(s) `aa`.

## Important APIs/Data Structures
Meson call surface: `project`, `find_program`, `custom_target`. Local variables/data objects: `nope`. Declared target name(s): `aa`.

## Control Flow
Evaluation starts at `project()` so Meson initializes language compilers and default options. Dependency/tool discovery covers dependency calls none visible, module imports none visible, and programs `nonexisting`. Target declarations create the build graph nodes that later compile, link, generate, install, or feed tests.

## Dependencies
helper program(s): `nonexisting`.

## Integration Points
Integrates with the Meson test suite as the build definition for `26 noprog use` in the `failing` area. Companion source, option, and `test.json` files in the same directory provide compile inputs and harness expectations.

## Risks
The main risks are argument validation drift, platform-specific dependency availability, and changes in Meson interpreter semantics that could turn an expected failure into a skip or an unexpected pass.

## Test/Build Signals
Configure-time signal comes from Meson parsing this file and producing the expected case outcome. Build/test signal comes from declared target(s) `aa` and registered test(s) none visible.
