# Research: sources/meson/test cases/java/2 subdir/sub/meson.build

## Purpose
Defines a Java language support test for `2 subdir`. target fixture(s) `myprog`.

## Important APIs/Data Structures
Meson call surface: `jar`, `test`. Local variables/data objects: `javaprog`. Declared target name(s): `myprog`.

## Control Flow
Target declarations create the build graph nodes that later compile, link, generate, install, or feed tests. `test()` registers executable or script checks: `subdirtest`.

## Dependencies
the Meson interpreter, declared source files, and any compiler implied by `project()`.

## Integration Points
Integrates with the Meson test suite as the build definition for `2 subdir` in the `java` area. Companion source, option, and `test.json` files in the same directory provide compile inputs and harness expectations.

## Risks
The main risks are argument validation drift, platform-specific dependency availability, and changes in Meson interpreter semantics that could turn an expected failure into a skip or an unexpected pass.

## Test/Build Signals
Configure-time signal comes from Meson parsing this file and producing the expected case outcome. Build/test signal comes from declared target(s) `myprog` and registered test(s) `subdirtest`.
