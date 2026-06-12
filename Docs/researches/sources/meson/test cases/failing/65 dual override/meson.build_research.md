# Research: sources/meson/test cases/failing/65 dual override/meson.build

## Purpose
Defines a negative Meson configuration test for `65 dual override`. project name `yo dawg`. The surrounding harness expects configuration to fail.

## Important APIs/Data Structures
Meson call surface: `project`, `find_program`, `override_find_program`. Local variables/data objects: `p`.

## Control Flow
Evaluation starts at `project()` so Meson initializes language compilers and default options. Dependency/tool discovery covers dependency calls none visible, module imports none visible, and programs `overrides.py`, `override`.

## Dependencies
helper program(s): `overrides.py`, `override`.

## Integration Points
Integrates with the Meson test suite as the build definition for `65 dual override` in the `failing` area. Companion source, option, and `test.json` files in the same directory provide compile inputs and harness expectations.

## Risks
The main risks are argument validation drift, platform-specific dependency availability, and changes in Meson interpreter semantics that could turn an expected failure into a skip or an unexpected pass.

## Test/Build Signals
Configure-time signal comes from Meson parsing this file and producing the expected case outcome. Build/test signal comes from declared target(s) none visible and registered test(s) none visible.
