# Research: sources/meson/test cases/linuxlike/2 external library/meson.build

## Purpose
This Meson DSL file drives the `2 external library` fixture in the `linuxlike` Meson test family. Project metadata is declared in this file. Its role is to describe the build graph, dependency probes, generated artifacts, and test registrations that Meson's own test runner should exercise.

## Important APIs/Data Structures
Important Meson APIs and methods visible here are `project`, `meson.get_compiler`, `cc.find_library`, `main`, `nonexisting`, `assert`, `cc.links`, `declare_dependency`, `executable`, `test`. Assigned build variables include `cc`, `zlib`, `linkcode`, `nolinkcode`, `d1`, `d2`, `e`, `e2`, `intdep`, `exe2`, `depdep`, `exe3`. The important data structures are Meson dependency objects, target objects, include-directory objects, generated-file objects, and literal arrays/dictionaries passed as keyword arguments.

## Control Flow
Evaluation is declarative but ordered: Meson executes top-level statements, binds variables, enters any conditionals or subdirectories, then registers targets and tests. Visible branch/control constructs are no explicit conditionals; declared targets/tests include `zprog`, `zprog_alt`, `zprog2`, `zprog3`, `z`, `libtest`, `libtest_alt`, `libtest2`, `libtest3`.

## Dependencies
External or Meson-level dependencies named here are `z`. Sibling source references are `prog.c`. The file also depends on the Meson interpreter and the compiler/toolchain selected by the fixture family.

## Integration Points
This file integrates with Meson's test harness through the targets, dependency objects, subdirectories, and test entries it declares. Downstream integration points are the generated Ninja/build backend graph, Meson introspection data, and any `test.json` expectations for the same fixture directory.

## Risks
dependency discovery and fallback ordering can change behavior between host machines.

## Test/Build Signals
registered `test()` entries run under `meson test` and target creation must appear in Meson's introspection/build output. A useful validation signal is that `meson setup` and `meson test` for the specific fixture complete with the expected skip/fail behavior for the current platform.
