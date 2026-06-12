# Research: sources/meson/test cases/java/9 jni/lib/meson.build

## Purpose
Defines a Java language support test for `9 jni`.

## Important APIs/Data Structures
Meson call surface: `files`, `shared_module`, `declare_dependency`. Local variables/data objects: `sources`, `jnijava`, `jnijava_dep`.

## Control Flow
Dependency/tool discovery covers dependency calls `link_with : jnijava`, module imports none visible, and programs none visible.

## Dependencies
external dependency lookup(s): `link_with : jnijava`.

## Integration Points
Integrates with the Meson test suite as the build definition for `9 jni` in the `java` area. Companion source, option, and `test.json` files in the same directory provide compile inputs and harness expectations.

## Risks
The main risks are argument validation drift, platform-specific dependency availability, and changes in Meson interpreter semantics that could turn an expected failure into a skip or an unexpected pass.

## Test/Build Signals
Configure-time signal comes from Meson parsing this file and producing the expected case outcome. Build/test signal comes from declared target(s) none visible and registered test(s) none visible.
