# Research: sources/meson/test cases/failing/47 executable comparison/meson.build

## Purpose
Defines a negative Meson configuration test for `47 executable comparison`. project name `executable comparison`. The surrounding harness expects configuration to fail. target fixture(s) `prog1`, `prog2`.

## Important APIs/Data Structures
Meson call surface: `project`, `executable`, `assert`. Local variables/data objects: `exe1`, `exe2`. Declared target name(s): `prog1`, `prog2`.

## Control Flow
Evaluation starts at `project()` so Meson initializes language compilers and default options. Target declarations create the build graph nodes that later compile, link, generate, install, or feed tests.

## Dependencies
the Meson interpreter, declared source files, and any compiler implied by `project()`.

## Integration Points
Integrates with the Meson test suite as the build definition for `47 executable comparison` in the `failing` area. Companion source, option, and `test.json` files in the same directory provide compile inputs and harness expectations.

## Risks
The main risks are argument validation drift, platform-specific dependency availability, and changes in Meson interpreter semantics that could turn an expected failure into a skip or an unexpected pass.

## Test/Build Signals
Configure-time signal comes from Meson parsing this file and producing the expected case outcome. Build/test signal comes from declared target(s) `prog1`, `prog2` and registered test(s) none visible.
