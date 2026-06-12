# Research: sources/meson/test cases/java/9 jni/meson.build

## Purpose
Defines a Java language support test for `9 jni`. project name `jnijava`.

## Important APIs/Data Structures
Meson call surface: `project`, `system`, `error`, `cpu_family`, `import`, `get_compiler`, `find_program`, `dependency`, `has_header`, `subdir`, `test`, `format`, and 2 more. Local variables/data objects: `fs`, `javamod`, `cc`, `java`, `jni_dep`. Project language declaration(s): `c`, `java`.

## Control Flow
Evaluation starts at `project()` so Meson initializes language compilers and default options. It then descends into subdir(s) `src`, `lib` to extend the fixture. Dependency/tool discovery covers dependency calls `jni`, module imports `fs`, `java`, and programs `java`. `test()` registers executable or script checks: `jnitest`. The negative path is explicit through `error()` message(s): `MESON_SKIP_TEST: cygwin test failures`, `MESON_SKIP_TEST: failing builds on 32bit Windows because a 32bit JDK is not available in the Azure Pipelines Windows images`. Conditionals and loops vary the graph by options, host platform, dependency availability, or compiler identity.

## Dependencies
external dependency lookup(s): `jni`; Meson module(s): `fs`, `java`; helper program(s): `java`; subdirectory fixtures: `src`, `lib`.

## Integration Points
Integrates with the Meson test suite as the build definition for `9 jni` in the `java` area. Companion source, option, and `test.json` files in the same directory provide compile inputs and harness expectations.

## Risks
The main risks are argument validation drift, platform-specific dependency availability, and changes in Meson interpreter semantics that could turn an expected failure into a skip or an unexpected pass.

## Test/Build Signals
Configure-time signal comes from Meson parsing this file and producing the expected case outcome. Build/test signal comes from declared target(s) none visible and registered test(s) `jnitest`.
