# Research: sources/meson/test cases/frameworks/21 libwmf/meson.build

## Purpose
Defines a framework dependency integration test for `21 libwmf`. project name `libwmf test`. target fixture(s) `libwmf_prog`.

## Important APIs/Data Structures
Meson call surface: `project`, `find_program`, `found`, `is_cross_build`, `error`, `dependency`, `version`, `assert`, `split`, `length`, `format`, `message`, and 2 more. Local variables/data objects: `wm`, `libwmf_dep`, `libwmf_ver`, `ft_dep`, `e`. Declared target name(s): `libwmf_prog`.

## Control Flow
Evaluation starts at `project()` so Meson initializes language compilers and default options. Dependency/tool discovery covers dependency calls `libwmf`, `freetype2`, module imports none visible, and programs `libwmf-config`. Target declarations create the build graph nodes that later compile, link, generate, install, or feed tests. `test()` registers executable or script checks: `libwmftest`. The negative path is explicit through `error()` message(s): `MESON_SKIP_TEST: libwmf-config not installed`. Conditionals and loops vary the graph by options, host platform, dependency availability, or compiler identity.

## Dependencies
external dependency lookup(s): `libwmf`, `freetype2`; helper program(s): `libwmf-config`.

## Integration Points
Integrates with the Meson test suite as the build definition for `21 libwmf` in the `frameworks` area. Companion source, option, and `test.json` files in the same directory provide compile inputs and harness expectations.

## Risks
The main risks are argument validation drift, platform-specific dependency availability, and changes in Meson interpreter semantics that could turn an expected failure into a skip or an unexpected pass.

## Test/Build Signals
Configure-time signal comes from Meson parsing this file and producing the expected case outcome. Build/test signal comes from declared target(s) `libwmf_prog` and registered test(s) `libwmftest`.
