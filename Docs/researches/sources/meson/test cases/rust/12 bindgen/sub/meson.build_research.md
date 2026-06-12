# Research: sources/meson/test cases/rust/12 bindgen/sub/meson.build

## Purpose
This Meson DSL file drives the `12 bindgen/sub` fixture in the `rust` Meson test family. This file is a nested build fragment rather than the fixture root. Its role is to describe the build graph, dependency probes, generated artifacts, and test registrations that Meson's own test runner should exercise.

## Important APIs/Data Structures
Important Meson APIs and methods visible here are `rust.bindgen`, `configure_file`, `executable`, `test`, `header`. Assigned build variables include `gen_rs3`, `f3`, `rust_bin3`, `gen4`, `f4`, `rust_bin4`. The important data structures are Meson dependency objects, target objects, include-directory objects, generated-file objects, and literal arrays/dictionaries passed as keyword arguments.

## Control Flow
Evaluation is declarative but ordered: Meson executes top-level statements, binds variables, enters any conditionals or subdirectories, then registers targets and tests. Visible branch/control constructs are no explicit conditionals; declared targets/tests include `rust_bin3`, `rust_bin_subdir`, `generated header (subdir)`, `static header (subdir)`.

## Dependencies
External or Meson-level dependencies named here are no explicit external dependencies. Sibling source references are `gen.rs`, `../src/main2.rs`, `main3.rs`, `../src/header.h`, `header.rs`, `../src/main.rs`, `main.rs`. The file also depends on the Meson interpreter and the compiler/toolchain selected by the fixture family.

## Integration Points
This file integrates with Meson's test harness through the targets, dependency objects, subdirectories, and test entries it declares. Downstream integration points are the generated Ninja/build backend graph, Meson introspection data, and any `test.json` expectations for the same fixture directory.

## Risks
The main risk is that a small DSL edit changes Meson's expected graph shape without obvious source-level failures..

## Test/Build Signals
registered `test()` entries run under `meson test` and target creation must appear in Meson's introspection/build output. A useful validation signal is that `meson setup` and `meson test` for the specific fixture complete with the expected skip/fail behavior for the current platform.
