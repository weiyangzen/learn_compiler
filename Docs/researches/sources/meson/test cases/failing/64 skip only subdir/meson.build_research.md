# Research: sources/meson/test cases/failing/64 skip only subdir/meson.build

## Purpose
Defines a negative Meson configuration test for `64 skip only subdir`. project name `example exit`. The surrounding harness expects configuration to fail. target fixture(s) `main`.

## Important APIs/Data Structures
Meson call surface: `project`, `subdir`, `message`, `executable`. Local variables/data objects: none visible. Declared target name(s): `main`.

## Control Flow
Evaluation starts at `project()` so Meson initializes language compilers and default options. It then descends into subdir(s) `subdir` to extend the fixture. Target declarations create the build graph nodes that later compile, link, generate, install, or feed tests.

## Dependencies
subdirectory fixtures: `subdir`.

## Integration Points
Integrates with the Meson test suite as the build definition for `64 skip only subdir` in the `failing` area. Companion source, option, and `test.json` files in the same directory provide compile inputs and harness expectations.

## Risks
The main risks are argument validation drift, platform-specific dependency availability, and changes in Meson interpreter semantics that could turn an expected failure into a skip or an unexpected pass.

## Test/Build Signals
Configure-time signal comes from Meson parsing this file and producing the expected case outcome. Build/test signal comes from declared target(s) `main` and registered test(s) none visible.
