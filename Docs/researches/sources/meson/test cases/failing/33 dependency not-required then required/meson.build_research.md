# Research: sources/meson/test cases/failing/33 dependency not-required then required/meson.build

## Purpose
Defines a negative Meson configuration test for `33 dependency not-required then required`. project name `dep-test`. The surrounding harness expects configuration to fail.

## Important APIs/Data Structures
Meson call surface: `project`, `dependency`. Local variables/data objects: `foo_dep`, `bar_dep`.

## Control Flow
Evaluation starts at `project()` so Meson initializes language compilers and default options. Dependency/tool discovery covers dependency calls `foo-bar-xyz-12.3`, module imports none visible, and programs none visible.

## Dependencies
external dependency lookup(s): `foo-bar-xyz-12.3`.

## Integration Points
Integrates with the Meson test suite as the build definition for `33 dependency not-required then required` in the `failing` area. Companion source, option, and `test.json` files in the same directory provide compile inputs and harness expectations.

## Risks
The main risks are argument validation drift, platform-specific dependency availability, and changes in Meson interpreter semantics that could turn an expected failure into a skip or an unexpected pass.

## Test/Build Signals
Configure-time signal comes from Meson parsing this file and producing the expected case outcome. Build/test signal comes from declared target(s) none visible and registered test(s) none visible.
