# Research: sources/meson/test cases/failing/78 gtest dependency with version/meson.build

## Purpose
Defines a negative Meson configuration test for `78 gtest dependency with version`. project name `gtest dependency with version`. The file intentionally reaches an error path.

## Important APIs/Data Structures
Meson call surface: `project`, `dependency`, `found`, `error`. Local variables/data objects: `dep`.

## Control Flow
Evaluation starts at `project()` so Meson initializes language compilers and default options. Dependency/tool discovery covers dependency calls `gtest`, module imports none visible, and programs none visible. The negative path is explicit through `error()` message(s): `MESON_SKIP_TEST test requires gtest`. Conditionals and loops vary the graph by options, host platform, dependency availability, or compiler identity.

## Dependencies
external dependency lookup(s): `gtest`.

## Integration Points
Integrates with the Meson test suite as the build definition for `78 gtest dependency with version` in the `failing` area. Companion source, option, and `test.json` files in the same directory provide compile inputs and harness expectations.

## Risks
The main risks are argument validation drift, platform-specific dependency availability, and changes in Meson interpreter semantics that could turn an expected failure into a skip or an unexpected pass.

## Test/Build Signals
Configure-time signal comes from Meson parsing this file and producing the expected case outcome. Build/test signal comes from declared target(s) none visible and registered test(s) none visible.
