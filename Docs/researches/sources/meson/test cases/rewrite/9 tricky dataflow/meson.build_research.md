# Research: sources/meson/test cases/rewrite/9 tricky dataflow/meson.build

## Purpose
This Meson DSL file drives the `9 tricky dataflow` fixture in the `rewrite` Meson test family. Project metadata is declared in this file. Its role is to describe the build graph, dependency probes, generated artifacts, and test registrations that Meson's own test runner should exercise.

## Important APIs/Data Structures
Important Meson APIs and methods visible here are `project`, `library`, `executable`, `host_machine.system`, `custom_target`, `generator`, `find_program`, `gen.process`. Assigned build variables include `begin`, `tgt1`, `distraction`, `tgt2_srcs`, `tgt34_srcs`, `dont_add_here_5`, `ct`, `dont_add_here_6`, `gen`, `generated`, `var`. The important data structures are Meson dependency objects, target objects, include-directory objects, generated-file objects, and literal arrays/dictionaries passed as keyword arguments.

## Control Flow
Evaluation is declarative but ordered: Meson executes top-level statements, binds variables, enters any conditionals or subdirectories, then registers targets and tests. Visible branch/control constructs are `if`; declared targets/tests include `distraction`, `tgt2`, `tgt3`, `tgt4`, `tgt5`, `tgt6`, `tgt7`, `tgt1`, `ct`.

## Dependencies
External or Meson-level dependencies named here are `cp`. Sibling source references are `foo.c`, `bar.c`, `out.c`, `@BASENAME@_copy.c`. The file also depends on the Meson interpreter and the compiler/toolchain selected by the fixture family.

## Integration Points
This file integrates with Meson's test harness through the targets, dependency objects, subdirectories, and test entries it declares. Downstream integration points are the generated Ninja/build backend graph, Meson introspection data, and any `test.json` expectations for the same fixture directory.

## Risks
dependency discovery and fallback ordering can change behavior between host machines, generated-file and external-program ordering must be preserved, and platform guards make coverage dependent on OS and compiler identity.

## Test/Build Signals
target creation must appear in Meson's introspection/build output. A useful validation signal is that `meson setup` and `meson test` for the specific fixture complete with the expected skip/fail behavior for the current platform.
