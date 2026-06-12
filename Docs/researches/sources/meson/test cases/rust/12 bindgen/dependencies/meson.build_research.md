# Research: sources/meson/test cases/rust/12 bindgen/dependencies/meson.build

## Purpose
This Meson DSL file drives the `12 bindgen/dependencies` fixture in the `rust` Meson test family. This file is a nested build fragment rather than the fixture root. Its role is to describe the build graph, dependency probes, generated artifacts, and test registrations that Meson's own test runner should exercise.

## Important APIs/Data Structures
Important Meson APIs and methods visible here are `dependency`, `rust.bindgen`, `static_library`, `dep_zlib.partial_dependency`, `rust.test`, `declare_dependency`, `include_directories`, `executable`, `structured_sources`, `test`. Assigned build variables include `dep_zlib`, `external_dep_rs`, `external_dep`, `int_dep`, `internal_dep_rs`, `c_lib2`, `rust_bin_int_dep`. The important data structures are Meson dependency objects, target objects, include-directory objects, generated-file objects, and literal arrays/dictionaries passed as keyword arguments.

## Control Flow
Evaluation is declarative but ordered: Meson executes top-level statements, binds variables, enters any conditionals or subdirectories, then registers targets and tests. Visible branch/control constructs are no explicit conditionals; declared targets/tests include `rust_bin_int_dep`, `external_dep`, `clib2`, `external dep`, `generated header dependency`.

## Dependencies
External or Meson-level dependencies named here are `zlib`. Sibling source references are `external_dep.h`, `external_dep.rs`, `internal_dep.h`, `internal_dep.rs`, `clib2.c`, `internal_main.rs`. The file also depends on the Meson interpreter and the compiler/toolchain selected by the fixture family.

## Integration Points
This file integrates with Meson's test harness through the targets, dependency objects, subdirectories, and test entries it declares. Downstream integration points are the generated Ninja/build backend graph, Meson introspection data, and any `test.json` expectations for the same fixture directory.

## Risks
dependency discovery and fallback ordering can change behavior between host machines.

## Test/Build Signals
registered `test()` entries run under `meson test` and target creation must appear in Meson's introspection/build output. A useful validation signal is that `meson setup` and `meson test` for the specific fixture complete with the expected skip/fail behavior for the current platform.
