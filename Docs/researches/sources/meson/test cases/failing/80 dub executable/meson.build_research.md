# Research: sources/meson/test cases/failing/80 dub executable/meson.build

## Purpose
Defines a negative Meson configuration test for `80 dub executable`. project name `dub`. The file intentionally reaches an error path. target fixture(s) `executable`.

## Important APIs/Data Structures
Meson call surface: `project`, `add_languages`, `error`, `find_program`, `found`, `dependency`, `library`. Local variables/data objects: none visible. Declared target name(s): `executable`.

## Control Flow
Evaluation starts at `project()` so Meson initializes language compilers and default options. Dependency/tool discovery covers dependency calls `dubtestproject:test1`, module imports none visible, and programs `dub`. Target declarations create the build graph nodes that later compile, link, generate, install, or feed tests. The negative path is explicit through `error()` message(s): `MESON_SKIP_TEST test requires D compiler`, `MESON_SKIP_TEST test requires dub`. Conditionals and loops vary the graph by options, host platform, dependency availability, or compiler identity.

## Dependencies
external dependency lookup(s): `dubtestproject:test1`; helper program(s): `dub`.

## Integration Points
Integrates with the Meson test suite as the build definition for `80 dub executable` in the `failing` area. Companion source, option, and `test.json` files in the same directory provide compile inputs and harness expectations.

## Risks
The main risks are argument validation drift, platform-specific dependency availability, and changes in Meson interpreter semantics that could turn an expected failure into a skip or an unexpected pass.

## Test/Build Signals
Configure-time signal comes from Meson parsing this file and producing the expected case outcome. Build/test signal comes from declared target(s) `executable` and registered test(s) none visible.
