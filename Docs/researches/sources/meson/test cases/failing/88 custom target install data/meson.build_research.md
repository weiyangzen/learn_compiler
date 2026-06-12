# Research: sources/meson/test cases/failing/88 custom target install data/meson.build

## Purpose
Defines a negative Meson configuration test for `88 custom target install data`. project name `custom target install data`. The surrounding harness expects configuration to fail. target fixture(s) `Info.plist`.

## Important APIs/Data Structures
Meson call surface: `project`, `find_program`, `custom_target`, `install_data`. Local variables/data objects: `preproc`, `t`. Declared target name(s): `Info.plist`.

## Control Flow
Evaluation starts at `project()` so Meson initializes language compilers and default options. Dependency/tool discovery covers dependency calls none visible, module imports none visible, and programs `preproc.py`. Target declarations create the build graph nodes that later compile, link, generate, install, or feed tests.

## Dependencies
helper program(s): `preproc.py`.

## Integration Points
Integrates with the Meson test suite as the build definition for `88 custom target install data` in the `failing` area. Companion source, option, and `test.json` files in the same directory provide compile inputs and harness expectations.

## Risks
The main risks are argument validation drift, platform-specific dependency availability, and changes in Meson interpreter semantics that could turn an expected failure into a skip or an unexpected pass.

## Test/Build Signals
Configure-time signal comes from Meson parsing this file and producing the expected case outcome. Build/test signal comes from declared target(s) `Info.plist` and registered test(s) none visible.
