# Research: sources/meson/test cases/rust/12 bindgen/cpp/meson.build

## Purpose
This Meson DSL file drives the `12 bindgen/cpp` fixture in the `rust` Meson test family. This file is a nested build fragment rather than the fixture root. Its role is to describe the build graph, dependency probes, generated artifacts, and test registrations that Meson's own test runner should exercise.

## Important APIs/Data Structures
Important Meson APIs and methods visible here are `import`, `fs.copyfile`, `rust.bindgen`, `executable`, `structured_sources`, `test`. Assigned build variables include `fs`, `cpp_header`, `cpp_bind_override`, `cpp_exe2`. The important data structures are Meson dependency objects, target objects, include-directory objects, generated-file objects, and literal arrays/dictionaries passed as keyword arguments.

## Control Flow
Evaluation is declarative but ordered: Meson executes top-level statements, binds variables, enters any conditionals or subdirectories, then registers targets and tests. Visible branch/control constructs are no explicit conditionals; declared targets/tests include `cpp_exe2`, `cpp-forced`.

## Dependencies
External or Meson-level dependencies named here are `fs`. Sibling source references are `../src/header.hpp`, `cpp_header.h`, `generated-cpp.rs`, `../src/cpp.rs`. The file also depends on the Meson interpreter and the compiler/toolchain selected by the fixture family.

## Integration Points
This file integrates with Meson's test harness through the targets, dependency objects, subdirectories, and test entries it declares. Downstream integration points are the generated Ninja/build backend graph, Meson introspection data, and any `test.json` expectations for the same fixture directory.

## Risks
dependency discovery and fallback ordering can change behavior between host machines.

## Test/Build Signals
registered `test()` entries run under `meson test` and target creation must appear in Meson's introspection/build output. A useful validation signal is that `meson setup` and `meson test` for the specific fixture complete with the expected skip/fail behavior for the current platform.
