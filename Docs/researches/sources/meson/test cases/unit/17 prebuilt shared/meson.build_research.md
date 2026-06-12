# Research: sources/meson/test cases/unit/17 prebuilt shared/meson.build

## Purpose
This Meson DSL file drives the `17 prebuilt shared` fixture in the `unit` Meson test family. Project metadata is declared in this file. Its role is to describe the build graph, dependency probes, generated artifacts, and test registrations that Meson's own test runner should exercise.

## Important APIs/Data Structures
Important Meson APIs and methods visible here are `project`, `get_option`, `meson.current_source_dir`, `meson.get_compiler`, `cc.find_library`, `dependency`, `executable`, `test`, `declare_dependency`, `static_library`, `rejected`. Assigned build variables include `search_dir`, `cc`, `shlib`, `exe`, `d`, `exe2`, `stlib`, `rejected`, `rejected_whole`. The important data structures are Meson dependency objects, target objects, include-directory objects, generated-file objects, and literal arrays/dictionaries passed as keyword arguments.

## Control Flow
Evaluation is declarative but ordered: Meson executes top-level statements, binds variables, enters any conditionals or subdirectories, then registers targets and tests. Visible branch/control constructs are `if`; declared targets/tests include `patron`, `another_visitor`, `rejected`, `rejected_whole`, `alexandria`, `visitation`, `another`, `rejected (whole archive)`.

## Dependencies
External or Meson-level dependencies named here are `alexandria`. Sibling source references are `patron.c`, `another_visitor.c`, `rejected.c`, `rejected_main.c`. The file also depends on the Meson interpreter and the compiler/toolchain selected by the fixture family.

## Integration Points
This file integrates with Meson's test harness through the targets, dependency objects, subdirectories, and test entries it declares. Downstream integration points are the generated Ninja/build backend graph, Meson introspection data, and any `test.json` expectations for the same fixture directory.

## Risks
dependency discovery and fallback ordering can change behavior between host machines.

## Test/Build Signals
registered `test()` entries run under `meson test` and target creation must appear in Meson's introspection/build output. A useful validation signal is that `meson setup` and `meson test` for the specific fixture complete with the expected skip/fail behavior for the current platform.
