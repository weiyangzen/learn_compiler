# Research: sources/meson/test cases/failing/31 exe static shared/meson.build

## Purpose
Defines a negative Meson configuration test for `31 exe static shared`. project name `statchain`. The file intentionally reaches an error path. target fixture(s) `stat`, `shr2`, `prog`.

## Important APIs/Data Structures
Meson call surface: `project`, `system`, `error`, `static_library`, `shared_library`, `executable`, `test`. Local variables/data objects: `host_system`, `statlib`, `shlib2`, `exe`. Project language declaration(s): `c`. Declared target name(s): `stat`, `shr2`, `prog`.

## Control Flow
Evaluation starts at `project()` so Meson initializes language compilers and default options. Target declarations create the build graph nodes that later compile, link, generate, install, or feed tests. `test()` registers executable or script checks: `runtest`. The negative path is explicit through `error()` message(s): `MESON_SKIP_TEST test only fails on Linux and BSD`. Conditionals and loops vary the graph by options, host platform, dependency availability, or compiler identity.

## Dependencies
the Meson interpreter, declared source files, and any compiler implied by `project()`.

## Integration Points
Integrates with the Meson test suite as the build definition for `31 exe static shared` in the `failing` area. Companion source, option, and `test.json` files in the same directory provide compile inputs and harness expectations.

## Risks
The main risks are argument validation drift, platform-specific dependency availability, and changes in Meson interpreter semantics that could turn an expected failure into a skip or an unexpected pass.

## Test/Build Signals
Configure-time signal comes from Meson parsing this file and producing the expected case outcome. Build/test signal comes from declared target(s) `stat`, `shr2`, `prog` and registered test(s) `runtest`.
