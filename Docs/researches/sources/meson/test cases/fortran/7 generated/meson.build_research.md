# Research: sources/meson/test cases/fortran/7 generated/meson.build

## Purpose
Defines a Fortran language support test for `7 generated`. project name `generated`. target fixture(s) `mod3`, `configure_file`, `find_program('gen.py`, `generator`.

## Important APIs/Data Structures
Meson call surface: `project`, `configuration_data`, `set`, `import`, `copyfile`, `library`, `format`, `configure_file`, `executable`, `test`, `generator`, `find_program`, and 1 more. Local variables/data objects: `conf_data`, `mod3_f`, `three`, `templates_basenames`, `generated_sources`, `infilename`, `outfilename`, `outfile`, `sources`, `exe`, `gen`. Project language declaration(s): `fortran`. Declared target name(s): `mod3`, `configure_file`, `find_program('gen.py`, `generator`.

## Control Flow
Evaluation starts at `project()` so Meson initializes language compilers and default options. Dependency/tool discovery covers dependency calls none visible, module imports `fs`, and programs `gen.py`. Target declarations create the build graph nodes that later compile, link, generate, install, or feed tests. `test()` registers executable or script checks: `configure_file`, `generator`. Conditionals and loops vary the graph by options, host platform, dependency availability, or compiler identity.

## Dependencies
Meson module(s): `fs`; helper program(s): `gen.py`.

## Integration Points
Integrates with the Meson test suite as the build definition for `7 generated` in the `fortran` area. Companion source, option, and `test.json` files in the same directory provide compile inputs and harness expectations.

## Risks
The main risks are argument validation drift, platform-specific dependency availability, and changes in Meson interpreter semantics that could turn an expected failure into a skip or an unexpected pass.

## Test/Build Signals
Configure-time signal comes from Meson parsing this file and producing the expected case outcome. Build/test signal comes from declared target(s) `mod3`, `configure_file`, `find_program('gen.py`, `generator` and registered test(s) `configure_file`, `generator`.
