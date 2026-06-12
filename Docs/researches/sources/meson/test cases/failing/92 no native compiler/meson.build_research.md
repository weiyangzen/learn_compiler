# Research: sources/meson/test cases/failing/92 no native compiler/meson.build

## Purpose
Defines a negative Meson configuration test for `92 no native compiler`. project name `no native compiler`. The file intentionally reaches an error path. target fixture(s) `main`.

## Important APIs/Data Structures
Meson call surface: `project`, `is_cross_build`, `error`, `add_languages`, `executable`. Local variables/data objects: none visible. Declared target name(s): `main`.

## Control Flow
Evaluation starts at `project()` so Meson initializes language compilers and default options. Target declarations create the build graph nodes that later compile, link, generate, install, or feed tests. The negative path is explicit through `error()` message(s): `MESON_SKIP_TEST test only applicable when cross building.`, `MESON_SKIP_TEST test only applicable when native compiler not available.`. Conditionals and loops vary the graph by options, host platform, dependency availability, or compiler identity.

## Dependencies
the Meson interpreter, declared source files, and any compiler implied by `project()`.

## Integration Points
Integrates with the Meson test suite as the build definition for `92 no native compiler` in the `failing` area. Companion source, option, and `test.json` files in the same directory provide compile inputs and harness expectations.

## Risks
The main risks are argument validation drift, platform-specific dependency availability, and changes in Meson interpreter semantics that could turn an expected failure into a skip or an unexpected pass.

## Test/Build Signals
Configure-time signal comes from Meson parsing this file and producing the expected case outcome. Build/test signal comes from declared target(s) `main` and registered test(s) none visible.
