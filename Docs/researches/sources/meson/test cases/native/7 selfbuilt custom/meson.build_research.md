# Research: sources/meson/test cases/native/7 selfbuilt custom/meson.build

## Purpose
This Meson DSL file drives the `7 selfbuilt custom` fixture in the `native` Meson test family. Project metadata is declared in this file. Its role is to describe the build graph, dependency probes, generated artifacts, and test registrations that Meson's own test runner should exercise.

## Important APIs/Data Structures
Important Meson APIs and methods visible here are `project`, `executable`, `custom_target`, `test`, `library`, `meson.is_cross_build`, `meson.can_run_host_binaries`. Assigned build variables include `tool`, `hfile`, `main`, `lib`, `checkarg`, `ctlib`, `checkarg_host`, `ctlib_host`. The important data structures are Meson dependency objects, target objects, include-directory objects, generated-file objects, and literal arrays/dictionaries passed as keyword arguments.

## Control Flow
Evaluation is declarative but ordered: Meson executes top-level statements, binds variables, enters any conditionals or subdirectories, then registers targets and tests. Visible branch/control constructs are `if`; declared targets/tests include `tool`, `mainprog`, `checkarg`, `checkarg_host`, `libtool`, `datah`, `ctlib`, `ctlib_host`, `maintest`.

## Dependencies
External or Meson-level dependencies named here are no explicit external dependencies. Sibling source references are `tool.cpp`, `data.h`, `mainprog.cpp`, `checkarg.cpp`. The file also depends on the Meson interpreter and the compiler/toolchain selected by the fixture family.

## Integration Points
This file integrates with Meson's test harness through the targets, dependency objects, subdirectories, and test entries it declares. Downstream integration points are the generated Ninja/build backend graph, Meson introspection data, and any `test.json` expectations for the same fixture directory.

## Risks
generated-file and external-program ordering must be preserved.

## Test/Build Signals
registered `test()` entries run under `meson test` and target creation must appear in Meson's introspection/build output. A useful validation signal is that `meson setup` and `meson test` for the specific fixture complete with the expected skip/fail behavior for the current platform.
