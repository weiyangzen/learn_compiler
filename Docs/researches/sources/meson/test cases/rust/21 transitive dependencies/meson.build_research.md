# Research: sources/meson/test cases/rust/21 transitive dependencies/meson.build

## Purpose
This Meson DSL file drives the `21 transitive dependencies` fixture in the `rust` Meson test family. Project metadata is declared in this file. Its role is to describe the build graph, dependency probes, generated artifacts, and test registrations that Meson's own test runner should exercise.

## Important APIs/Data Structures
Important Meson APIs and methods visible here are `project`, `subdir`, `executable`, `import`, `rust.proc_macro`, `static_library`, `shared_library`, `test`. Assigned build variables include `main`, `rust`, `pm`, `foo`, `exe`, `static1`, `static2`. The important data structures are Meson dependency objects, target objects, include-directory objects, generated-file objects, and literal arrays/dictionaries passed as keyword arguments.

## Control Flow
Evaluation is declarative but ordered: Meson executes top-level statements, binds variables, enters any conditionals or subdirectories, then registers targets and tests. Visible branch/control constructs are `subdir`; declared targets/tests include `main`, `main-with-staticlib`, `footest`, `app`, `foo-rs`, `static1`, `static2`, `shared`.

## Dependencies
External or Meson-level dependencies named here are `rust`. Sibling source references are `main.rs`, `main-with-staticlib.rs`, `proc.rs`, `foo.rs`, `foo.c`, `static1.c`, `static2.c`, `app.rs`. The file also depends on the Meson interpreter and the compiler/toolchain selected by the fixture family.

## Integration Points
This file integrates with Meson's test harness through the targets, dependency objects, subdirectories, and test entries it declares. Downstream integration points are the generated Ninja/build backend graph, Meson introspection data, and any `test.json` expectations for the same fixture directory.

## Risks
dependency discovery and fallback ordering can change behavior between host machines.

## Test/Build Signals
registered `test()` entries run under `meson test` and target creation must appear in Meson's introspection/build output. A useful validation signal is that `meson setup` and `meson test` for the specific fixture complete with the expected skip/fail behavior for the current platform.
