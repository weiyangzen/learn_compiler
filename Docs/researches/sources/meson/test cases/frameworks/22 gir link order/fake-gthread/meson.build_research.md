# Research: sources/meson/test cases/frameworks/22 gir link order/fake-gthread/meson.build

## Purpose
Defines a framework dependency integration test for `22 gir link order`. target fixture(s) `gthread-2.0`.

## Important APIs/Data Structures
Meson call surface: `shared_library`, `include_directories`, `declare_dependency`. Local variables/data objects: `fake_gthread_sources`, `fake_gthread_lib`, `fake_gthread_includes`, `fake_gthread`. Declared target name(s): `gthread-2.0`.

## Control Flow
Dependency/tool discovery covers dependency calls `include_directories : fake_gthread_includes`, module imports none visible, and programs none visible. Target declarations create the build graph nodes that later compile, link, generate, install, or feed tests.

## Dependencies
external dependency lookup(s): `include_directories : fake_gthread_includes`.

## Integration Points
Integrates with the Meson test suite as the build definition for `22 gir link order` in the `frameworks` area. Companion source, option, and `test.json` files in the same directory provide compile inputs and harness expectations.

## Risks
The main risks are argument validation drift, platform-specific dependency availability, and changes in Meson interpreter semantics that could turn an expected failure into a skip or an unexpected pass.

## Test/Build Signals
Configure-time signal comes from Meson parsing this file and producing the expected case outcome. Build/test signal comes from declared target(s) `gthread-2.0` and registered test(s) none visible.
