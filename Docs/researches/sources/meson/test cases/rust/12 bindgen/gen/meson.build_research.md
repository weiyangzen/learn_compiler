# Research: sources/meson/test cases/rust/12 bindgen/gen/meson.build

## Purpose
This Meson DSL file drives the `12 bindgen/gen` fixture in the `rust` Meson test family. This file is a nested build fragment rather than the fixture root. Its role is to describe the build graph, dependency probes, generated artifacts, and test registrations that Meson's own test runner should exercise.

## Important APIs/Data Structures
Important Meson APIs and methods visible here are `custom_target`, `find_program`, `meson.project_source_root`. Assigned build variables include `gen_h`, `gen2_h`. The important data structures are Meson dependency objects, target objects, include-directory objects, generated-file objects, and literal arrays/dictionaries passed as keyword arguments.

## Control Flow
Evaluation is declarative but ordered: Meson executes top-level statements, binds variables, enters any conditionals or subdirectories, then registers targets and tests. Visible branch/control constructs are no explicit conditionals; declared targets/tests include `gen.h`, `other.h`.

## Dependencies
External or Meson-level dependencies named here are `gen_header.py`. Sibling source references are `gen.h`, `gen_header.py`, `src/header.h`, `other.h`, `include/other.h`. The file also depends on the Meson interpreter and the compiler/toolchain selected by the fixture family.

## Integration Points
This file integrates with Meson's test harness through the targets, dependency objects, subdirectories, and test entries it declares. Downstream integration points are the generated Ninja/build backend graph, Meson introspection data, and any `test.json` expectations for the same fixture directory.

## Risks
dependency discovery and fallback ordering can change behavior between host machines and generated-file and external-program ordering must be preserved.

## Test/Build Signals
target creation must appear in Meson's introspection/build output. A useful validation signal is that `meson setup` and `meson test` for the specific fixture complete with the expected skip/fail behavior for the current platform.
