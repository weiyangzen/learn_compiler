# Research: sources/meson/test cases/unit/18 pkgconfig static/meson.build

## Purpose
This Meson DSL file drives the `18 pkgconfig static` fixture in the `unit` Meson test family. Project metadata is declared in this file. Its role is to describe the build graph, dependency probes, generated artifacts, and test registrations that Meson's own test runner should exercise.

## Important APIs/Data Structures
Important Meson APIs and methods visible here are `project`, `build_machine.system`, `meson.source_root`, `split`, `format`, `join`, `message`, `prefix.split`, `configuration_data`, `conf.set`, `configure_file`, `dependency`, `test`, `executable`. Assigned build variables include `prefix`, `prefix_parts`, `drive`, `new_parts`, `conf`, `foo_dep`. The important data structures are Meson dependency objects, target objects, include-directory objects, generated-file objects, and literal arrays/dictionaries passed as keyword arguments.

## Control Flow
Evaluation is declarative but ordered: Meson executes top-level statements, binds variables, enters any conditionals or subdirectories, then registers targets and tests. Visible branch/control constructs are `if`, `foreach`; declared targets/tests include `foomain`, `footest`.

## Dependencies
External or Meson-level dependencies named here are `foo`. Sibling source references are `foo.pc.in`, `main.c`. The file also depends on the Meson interpreter and the compiler/toolchain selected by the fixture family.

## Integration Points
This file integrates with Meson's test harness through the targets, dependency objects, subdirectories, and test entries it declares. Downstream integration points are the generated Ninja/build backend graph, Meson introspection data, and any `test.json` expectations for the same fixture directory.

## Risks
dependency discovery and fallback ordering can change behavior between host machines and platform guards make coverage dependent on OS and compiler identity.

## Test/Build Signals
registered `test()` entries run under `meson test` and target creation must appear in Meson's introspection/build output. A useful validation signal is that `meson setup` and `meson test` for the specific fixture complete with the expected skip/fail behavior for the current platform.
