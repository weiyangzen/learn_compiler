# Research: sources/meson/test cases/format/5 transform/meson.build

## Purpose
Defines a Meson source formatting test for `5 transform`. project name `format`. target fixture(s) `input: [config_file`.

## Important APIs/Data Structures
Meson call surface: `project`, `import`, `find_program`, `files`, `get_option`, `custom_target`, `test`. Local variables/data objects: `fs`, `meson_cmd`, `file_compare`, `config`, `source`, `config_file`, `expected`, `transform`. Declared target name(s): `input: [config_file`. Build option reads: `fmt_config`.

## Control Flow
Evaluation starts at `project()` so Meson initializes language compilers and default options. Dependency/tool discovery covers dependency calls none visible, module imports `fs`, and programs `meson`. Target declarations create the build graph nodes that later compile, link, generate, install, or feed tests. `test()` registers executable or script checks: `transform`.

## Dependencies
Meson module(s): `fs`; helper program(s): `meson`.

## Integration Points
Integrates with the Meson test suite as the build definition for `5 transform` in the `format` area. Companion source, option, and `test.json` files in the same directory provide compile inputs and harness expectations.

## Risks
The main risks are argument validation drift, platform-specific dependency availability, and changes in Meson interpreter semantics that could turn an expected failure into a skip or an unexpected pass.

## Test/Build Signals
Configure-time signal comes from Meson parsing this file and producing the expected case outcome. Build/test signal comes from declared target(s) `input: [config_file` and registered test(s) `transform`.
