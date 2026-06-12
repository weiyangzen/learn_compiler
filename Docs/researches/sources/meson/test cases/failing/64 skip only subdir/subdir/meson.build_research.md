# Research: sources/meson/test cases/failing/64 skip only subdir/subdir/meson.build

## Purpose
Defines a negative Meson configuration test for `64 skip only subdir`. The file intentionally reaches an error path.

## Important APIs/Data Structures
Meson call surface: `subdir_done`, `error`. Local variables/data objects: none visible.

## Control Flow
The negative path is explicit through `error()` message(s): `Unreachable`.

## Dependencies
the Meson interpreter, declared source files, and any compiler implied by `project()`.

## Integration Points
Integrates with the Meson test suite as the build definition for `64 skip only subdir` in the `failing` area. Companion source, option, and `test.json` files in the same directory provide compile inputs and harness expectations.

## Risks
The main risks are argument validation drift, platform-specific dependency availability, and changes in Meson interpreter semantics that could turn an expected failure into a skip or an unexpected pass.

## Test/Build Signals
Configure-time signal comes from Meson parsing this file and producing the expected case outcome. Build/test signal comes from declared target(s) none visible and registered test(s) none visible.
