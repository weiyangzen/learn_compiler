# Research: sources/meson/test cases/java/10 resources/meson.build

## Purpose
Defines a Java language support test for `10 resources`. project name `resources`.

## Important APIs/Data Structures
Meson call surface: `project`, `backend`, `error`, `jar`, `subdir`. Local variables/data objects: none visible. Project language declaration(s): `java`.

## Control Flow
Evaluation starts at `project()` so Meson initializes language compilers and default options. It then descends into subdir(s) `src` to extend the fixture. The negative path is explicit through `error()` message(s): `MESON_SKIP_TEST: only valid on backends which support jar()`. Conditionals and loops vary the graph by options, host platform, dependency availability, or compiler identity.

## Dependencies
subdirectory fixtures: `src`.

## Integration Points
Integrates with the Meson test suite as the build definition for `10 resources` in the `java` area. Companion source, option, and `test.json` files in the same directory provide compile inputs and harness expectations.

## Risks
The main risks are argument validation drift, platform-specific dependency availability, and changes in Meson interpreter semantics that could turn an expected failure into a skip or an unexpected pass.

## Test/Build Signals
Configure-time signal comes from Meson parsing this file and producing the expected case outcome. Build/test signal comes from declared target(s) none visible and registered test(s) none visible.
