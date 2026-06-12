# Research: sources/meson/test cases/failing/3 missing subdir/meson.build

## Purpose
Defines a negative Meson configuration test for `3 missing subdir`. project name `subdir`. The surrounding harness expects configuration to fail.

## Important APIs/Data Structures
Meson call surface: `project`, `subdir`. Local variables/data objects: none visible.

## Control Flow
Evaluation starts at `project()` so Meson initializes language compilers and default options. It then descends into subdir(s) `missing` to extend the fixture.

## Dependencies
subdirectory fixtures: `missing`.

## Integration Points
Integrates with the Meson test suite as the build definition for `3 missing subdir` in the `failing` area. Companion source, option, and `test.json` files in the same directory provide compile inputs and harness expectations.

## Risks
The main risks are argument validation drift, platform-specific dependency availability, and changes in Meson interpreter semantics that could turn an expected failure into a skip or an unexpected pass.

## Test/Build Signals
Configure-time signal comes from Meson parsing this file and producing the expected case outcome. Build/test signal comes from declared target(s) none visible and registered test(s) none visible.
