# Research: sources/meson/test cases/native/9 override with exe/meson.build

## Purpose
This Meson DSL file drives the `9 override with exe` fixture in the `native` Meson test family. Project metadata is declared in this file. Its role is to describe the build graph, dependency probes, generated artifacts, and test registrations that Meson's own test runner should exercise.

## Important APIs/Data Structures
Important Meson APIs and methods visible here are `project`, `subproject`, `find_program`, `assert`, `prog.found`, `custom_target`, `generator`, `gen.process`, `message`, `prog.full_path`, `executable`. Assigned build variables include `sub`, `prog`, `custom1`, `gen`, `custom2`. The important data structures are Meson dependency objects, target objects, include-directory objects, generated-file objects, and literal arrays/dictionaries passed as keyword arguments.

## Control Flow
Evaluation is declarative but ordered: Meson executes top-level statements, binds variables, enters any conditionals or subdirectories, then registers targets and tests. Visible branch/control constructs are no explicit conditionals; declared targets/tests include `e1`, `e2`, `custom1`.

## Dependencies
External or Meson-level dependencies named here are `sub`, `foobar`. Sibling source references are `main1.c`, `@BASENAME@.c`. The file also depends on the Meson interpreter and the compiler/toolchain selected by the fixture family.

## Integration Points
This file integrates with Meson's test harness through the targets, dependency objects, subdirectories, and test entries it declares. Downstream integration points are the generated Ninja/build backend graph, Meson introspection data, and any `test.json` expectations for the same fixture directory.

## Risks
dependency discovery and fallback ordering can change behavior between host machines, subproject wrapping can mask system dependency behavior, and generated-file and external-program ordering must be preserved.

## Test/Build Signals
target creation must appear in Meson's introspection/build output. A useful validation signal is that `meson setup` and `meson test` for the specific fixture complete with the expected skip/fail behavior for the current platform.
