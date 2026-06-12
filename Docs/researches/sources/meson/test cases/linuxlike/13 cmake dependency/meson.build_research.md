# Research: sources/meson/test cases/linuxlike/13 cmake dependency/meson.build

## Purpose
This Meson DSL file drives the `13 cmake dependency` fixture in the `linuxlike` Meson test family. Project metadata is declared in this file. Its role is to describe the build graph, dependency probes, generated artifacts, and test registrations that Meson's own test runner should exercise.

## Important APIs/Data Structures
Important Meson APIs and methods visible here are `project`, `find_program`, `dependency`, `dep.version`, `cmake.version`, `version_compare`, `error`, `cmake`, `executable`, `assert`, `test`, `declare_dependency`, `depf2.found`, `found`, `verdep2.found`, `meson.get_compiler`, `cc.find_library`, `main`, plus 4 more. Assigned build variables include `cmake`, `dep`, `exe`, `dept`, `exet`, `dep2`, `exe2`, `depf1`, `depf2`, `depPrefEnv`, `depPrefEnv1`, `depPrefEnv2`, `depPrefEnv3`, `exe3`, `depm1`, `depm2`, `depm3`, `depio1`, plus 12 more. The important data structures are Meson dependency objects, target objects, include-directory objects, generated-file objects, and literal arrays/dictionaries passed as keyword arguments.

## Control Flow
Evaluation is declarative but ordered: Meson executes top-level statements, binds variables, enters any conditionals or subdirectories, then registers targets and tests. Visible branch/control constructs are `if`; declared targets/tests include `zlibprog`, `zlibprog_target`, `zlibprog2`, `zlibprog3`, `zlibprog4`, `testFlagSet1`, `testFlagSet2`, `z`, `zlibtest`, `zlibtest2`, `zlibtest3`, `zlibtest4`, `testFlagSetTest1`, `testFlagSetTest2`.

## Dependencies
External or Meson-level dependencies named here are `ZLIB`, `nvakuhrabnsdfasdf`, `cmMesonTestDep`, `cmMesonTestF1`, `cmMesonTestF2`, `cmMesonTestF3`, `SomethingLikeZLIB`, `ImportedOldStyle`, `ImportedTarget`, `cmMesonVersionedTestDep`, `cmake`, `z`. Sibling source references are `prog-checkver.c`, `prog.c`, `testFlagSet.c`. The file also depends on the Meson interpreter and the compiler/toolchain selected by the fixture family.

## Integration Points
This file integrates with Meson's test harness through the targets, dependency objects, subdirectories, and test entries it declares. Downstream integration points are the generated Ninja/build backend graph, Meson introspection data, and any `test.json` expectations for the same fixture directory.

## Risks
dependency discovery and fallback ordering can change behavior between host machines, CMake package metadata and imported target extraction are version-sensitive, and generated-file and external-program ordering must be preserved.

## Test/Build Signals
registered `test()` entries run under `meson test`, target creation must appear in Meson's introspection/build output, and neighboring `test.json` may constrain setup, installed files, or expected failures. A useful validation signal is that `meson setup` and `meson test` for the specific fixture complete with the expected skip/fail behavior for the current platform.
