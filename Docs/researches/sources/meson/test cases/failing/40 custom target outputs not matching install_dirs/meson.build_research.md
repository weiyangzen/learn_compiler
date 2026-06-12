# Research: sources/meson/test cases/failing/40 custom target outputs not matching install_dirs/meson.build

## Purpose
Defines a negative Meson configuration test for `40 custom target outputs not matching install_dirs`. project name `outputs not matching install_dirs`. The file intentionally reaches an error path. target fixture(s) `too-few-install-dirs`.

## Important APIs/Data Structures
Meson call surface: `project`, `find_program`, `backend`, `error`, `custom_target`, `join_paths`, `get_option`. Local variables/data objects: `gen`. Declared target name(s): `too-few-install-dirs`. Build option reads: `prefix`, `includedir`.

## Control Flow
Evaluation starts at `project()` so Meson initializes language compilers and default options. Dependency/tool discovery covers dependency calls none visible, module imports none visible, and programs `generator.py`. Target declarations create the build graph nodes that later compile, link, generate, install, or feed tests. The negative path is explicit through `error()` message(s): `MESON_SKIP_TEST test is only for the ninja backend`. Conditionals and loops vary the graph by options, host platform, dependency availability, or compiler identity.

## Dependencies
helper program(s): `generator.py`.

## Integration Points
Integrates with the Meson test suite as the build definition for `40 custom target outputs not matching install_dirs` in the `failing` area. Companion source, option, and `test.json` files in the same directory provide compile inputs and harness expectations.

## Risks
The main risks are argument validation drift, platform-specific dependency availability, and changes in Meson interpreter semantics that could turn an expected failure into a skip or an unexpected pass.

## Test/Build Signals
Configure-time signal comes from Meson parsing this file and producing the expected case outcome. Build/test signal comes from declared target(s) `too-few-install-dirs` and registered test(s) none visible.
