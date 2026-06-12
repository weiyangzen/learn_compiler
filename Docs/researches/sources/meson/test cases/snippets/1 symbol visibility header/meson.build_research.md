# Research: sources/meson/test cases/snippets/1 symbol visibility header/meson.build

## Purpose
This Meson DSL file drives the `1 symbol visibility header` fixture in the `snippets` Meson test family. Project metadata is declared in this file. Its role is to describe the build graph, dependency probes, generated artifacts, and test registrations that Meson's own test runner should exercise.

## Important APIs/Data Structures
Important Meson APIs and methods visible here are `project`, `dependency`, `executable`, `test`. Assigned build variables include `sta_dep`, `exe`, `sha_dep`, `static_only_dep`. The important data structures are Meson dependency objects, target objects, include-directory objects, generated-file objects, and literal arrays/dictionaries passed as keyword arguments.

## Control Flow
Evaluation is declarative but ordered: Meson executes top-level statements, binds variables, enters any conditionals or subdirectories, then registers targets and tests. Visible branch/control constructs are no explicit conditionals; declared targets/tests include `exe-sta`, `exe-sha`, `exe-static-only`, `test-sta`, `test-sha`, `test-static-only`.

## Dependencies
External or Meson-level dependencies named here are `mylib-sta`, `mylib-sha`, `static-only`. Sibling source references are `main.c`, `main-static-only.c`. The file also depends on the Meson interpreter and the compiler/toolchain selected by the fixture family.

## Integration Points
This file integrates with Meson's test harness through the targets, dependency objects, subdirectories, and test entries it declares. Downstream integration points are the generated Ninja/build backend graph, Meson introspection data, and any `test.json` expectations for the same fixture directory.

## Risks
dependency discovery and fallback ordering can change behavior between host machines and subproject wrapping can mask system dependency behavior.

## Test/Build Signals
registered `test()` entries run under `meson test` and target creation must appear in Meson's introspection/build output. A useful validation signal is that `meson setup` and `meson test` for the specific fixture complete with the expected skip/fail behavior for the current platform.
