# Research: sources/meson/test cases/fortran/15 include/meson.build

## Purpose
Defines a Fortran language support test for `15 include`. project name `Inclusive`. target fixture(s) `include_hierarchy`, `include_syntax`.

## Important APIs/Data Structures
Meson call surface: `project`, `import`, `executable`, `test`, `run_command`, `stdout`, `strip`, `split`, `version_compare`, `subproject`, `message`. Local variables/data objects: `cm`, `hier_exe`, `syntax_exe`, `ninja_version`, `cmake_version`. Project language declaration(s): `fortran`. Declared target name(s): `include_hierarchy`, `include_syntax`.

## Control Flow
Evaluation starts at `project()` so Meson initializes language compilers and default options. Dependency/tool discovery covers dependency calls none visible, module imports `cmake`, and programs none visible. Target declarations create the build graph nodes that later compile, link, generate, install, or feed tests. `test()` registers executable or script checks: `Fortran include file hierarchy`, `Fortran include file syntax`. Conditionals and loops vary the graph by options, host platform, dependency availability, or compiler identity.

## Dependencies
Meson module(s): `cmake`.

## Integration Points
Integrates with the Meson test suite as the build definition for `15 include` in the `fortran` area. Companion source, option, and `test.json` files in the same directory provide compile inputs and harness expectations.

## Risks
The main risks are argument validation drift, platform-specific dependency availability, and changes in Meson interpreter semantics that could turn an expected failure into a skip or an unexpected pass.

## Test/Build Signals
Configure-time signal comes from Meson parsing this file and producing the expected case outcome. Build/test signal comes from declared target(s) `include_hierarchy`, `include_syntax` and registered test(s) `Fortran include file hierarchy`, `Fortran include file syntax`.
