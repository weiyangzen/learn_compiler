# Research: sources/meson/test cases/rust/32 rust.workspace package/meson.build

## Purpose
This Meson DSL file drives the `32 rust.workspace package` fixture in the `rust` Meson test family. Project metadata is declared in this file. It also contains Meson negative-test blocks that assert configuration-time diagnostics. Its role is to describe the build graph, dependency probes, generated artifacts, and test registrations that Meson's own test runner should exercise.

## Important APIs/Data Structures
Important Meson APIs and methods visible here are `project`, `import`, `rust.workspace`, `workspace.packages`, `assert`, `cargo_ws.packages`, `cargo_ws.package`, `main_pkg.name`, `main_pkg.version`, `main_pkg.api`, `main_pkg.all_features`, `main_pkg.features`, `cargo_ws.subproject`, `hello_rs.name`, `hello_rs.version`, `hello_rs.api`, `hello_rs.all_features`, `hello_rs.features`, plus 14 more. Assigned build variables include `rust`, `cargo_ws`, `main_pkg`, `hello_rs`, `e`, `answer_rs`. The important data structures are Meson dependency objects, target objects, include-directory objects, generated-file objects, and literal arrays/dictionaries passed as keyword arguments.

## Control Flow
Evaluation is declarative but ordered: Meson executes top-level statements, binds variables, enters any conditionals or subdirectories, then registers targets and tests. Visible branch/control constructs are `testcase`; declared targets/tests include `package-test`.

## Dependencies
External or Meson-level dependencies named here are `hello`, `answer`, `rust`. Sibling source references are `src/main.rs`. The file also depends on the Meson interpreter and the compiler/toolchain selected by the fixture family.

## Integration Points
This file integrates with Meson's test harness through the targets, dependency objects, subdirectories, and test entries it declares. Downstream integration points are the generated Ninja/build backend graph, Meson introspection data, and any `test.json` expectations for the same fixture directory.

## Risks
dependency discovery and fallback ordering can change behavior between host machines and subproject wrapping can mask system dependency behavior.

## Test/Build Signals
registered `test()` entries run under `meson test`, negative configure cases must emit the expected diagnostic, and target creation must appear in Meson's introspection/build output. A useful validation signal is that `meson setup` and `meson test` for the specific fixture complete with the expected skip/fail behavior for the current platform.
