# Research: sources/meson/test cases/frameworks/24 libgcrypt/meson.build

## Purpose
Defines a framework dependency integration test for `24 libgcrypt`. project name `libgcrypt test`. target fixture(s) `libgcrypt_prog`.

## Important APIs/Data Structures
Meson call surface: `project`, `find_program`, `found`, `error`, `dependency`, `version`, `assert`, `split`, `length`, `format`, `message`, `executable`, and 1 more. Local variables/data objects: `wm`, `libgcrypt_dep`, `libgcrypt_ver`, `e`. Declared target name(s): `libgcrypt_prog`.

## Control Flow
Evaluation starts at `project()` so Meson initializes language compilers and default options. Dependency/tool discovery covers dependency calls `libgcrypt`, module imports none visible, and programs `libgcrypt-config`. Target declarations create the build graph nodes that later compile, link, generate, install, or feed tests. `test()` registers executable or script checks: `libgcrypttest`. The negative path is explicit through `error()` message(s): `MESON_SKIP_TEST: libgcrypt-config not installed`. Conditionals and loops vary the graph by options, host platform, dependency availability, or compiler identity.

## Dependencies
external dependency lookup(s): `libgcrypt`; helper program(s): `libgcrypt-config`.

## Integration Points
Integrates with the Meson test suite as the build definition for `24 libgcrypt` in the `frameworks` area. Companion source, option, and `test.json` files in the same directory provide compile inputs and harness expectations.

## Risks
The main risks are argument validation drift, platform-specific dependency availability, and changes in Meson interpreter semantics that could turn an expected failure into a skip or an unexpected pass.

## Test/Build Signals
Configure-time signal comes from Meson parsing this file and producing the expected case outcome. Build/test signal comes from declared target(s) `libgcrypt_prog` and registered test(s) `libgcrypttest`.
