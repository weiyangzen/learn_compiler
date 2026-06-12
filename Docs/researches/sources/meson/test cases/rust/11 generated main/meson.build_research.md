# Research: sources/meson/test cases/rust/11 generated main/meson.build

## Purpose
This Meson DSL file drives the `11 generated main` fixture in the `rust` Meson test family. Project metadata is declared in this file. Its role is to describe the build graph, dependency probes, generated artifacts, and test registrations that Meson's own test runner should exercise.

## Important APIs/Data Structures
Important Meson APIs and methods visible here are `project`, `find_program`, `custom_target`, `executable`, `generator`, `gener.process`, `subdir`. Assigned build variables include `gen`, `c`, `gener`. The important data structures are Meson dependency objects, target objects, include-directory objects, generated-file objects, and literal arrays/dictionaries passed as keyword arguments.

## Control Flow
Evaluation is declarative but ordered: Meson executes top-level statements, binds variables, enters any conditionals or subdirectories, then registers targets and tests. Visible branch/control constructs are `subdir`; declared targets/tests include `custom_target_main`, `custom_target_index_main`, `generator_main`, `custom_target_subdir_main`, `link_with_generated_lib`, `custom_target`.

## Dependencies
External or Meson-level dependencies named here are `gen.py`. Sibling source references are `gen.py`, `main.rs`, `@BASENAME@.rs`, `generated_lib_main.rs`. The file also depends on the Meson interpreter and the compiler/toolchain selected by the fixture family.

## Integration Points
This file integrates with Meson's test harness through the targets, dependency objects, subdirectories, and test entries it declares. Downstream integration points are the generated Ninja/build backend graph, Meson introspection data, and any `test.json` expectations for the same fixture directory.

## Risks
dependency discovery and fallback ordering can change behavior between host machines and generated-file and external-program ordering must be preserved.

## Test/Build Signals
target creation must appear in Meson's introspection/build output. A useful validation signal is that `meson setup` and `meson test` for the specific fixture complete with the expected skip/fail behavior for the current platform.
