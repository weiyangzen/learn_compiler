# Research: sources/meson/test cases/rust/18 proc-macro/meson.build

## Purpose
This Meson DSL file drives the `18 proc-macro` fixture in the `rust` Meson test family. Project metadata is declared in this file. Its role is to describe the build graph, dependency probes, generated artifacts, and test registrations that Meson's own test runner should exercise.

## Important APIs/Data Structures
Important Meson APIs and methods visible here are `project`, `build_machine.system`, `error`, `shared_library`, `executable`, `test`, `import`, `rust.proc_macro`, `subdir`, `static_library`. Assigned build variables include `pm`, `main`, `rust`, `staticlib`. The important data structures are Meson dependency objects, target objects, include-directory objects, generated-file objects, and literal arrays/dictionaries passed as keyword arguments.

## Control Flow
Evaluation is declarative but ordered: Meson executes top-level statements, binds variables, enters any conditionals or subdirectories, then registers targets and tests. Visible branch/control constructs are `if`, `subdir`; declared targets/tests include `main`, `main2`, `transitive-proc-macro`, `staticlib`, `proc_macro_examples`, `main_test`, `main_test2`.

## Dependencies
External or Meson-level dependencies named here are `rust`. Sibling source references are `proc.rs`, `use.rs`, `lib.rs`, `transitive-proc-macro.rs`. The file also depends on the Meson interpreter and the compiler/toolchain selected by the fixture family.

## Integration Points
This file integrates with Meson's test harness through the targets, dependency objects, subdirectories, and test entries it declares. Downstream integration points are the generated Ninja/build backend graph, Meson introspection data, and any `test.json` expectations for the same fixture directory.

## Risks
dependency discovery and fallback ordering can change behavior between host machines and platform guards make coverage dependent on OS and compiler identity.

## Test/Build Signals
registered `test()` entries run under `meson test` and target creation must appear in Meson's introspection/build output. A useful validation signal is that `meson setup` and `meson test` for the specific fixture complete with the expected skip/fail behavior for the current platform.
