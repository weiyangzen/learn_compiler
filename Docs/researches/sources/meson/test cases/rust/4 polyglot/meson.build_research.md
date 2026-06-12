# Research: sources/meson/test cases/rust/4 polyglot/meson.build

## Purpose
This Meson DSL file drives the `4 polyglot` fixture in the `rust` Meson test family. Project metadata is declared in this file. It also contains Meson negative-test blocks that assert configuration-time diagnostics. Its role is to describe the build graph, dependency probes, generated artifacts, and test registrations that Meson's own test runner should exercise.

## Important APIs/Data Structures
Important Meson APIs and methods visible here are `project`, `meson.get_compiler`, `underscorify`, `both_libraries`, `expect_error`, `build_target`, `executable`, `test`. Assigned build variables include `cc`, `allowed_map`, `name`, `src`, `rust_kwargs`, `l`, `e`. The important data structures are Meson dependency objects, target objects, include-directory objects, generated-file objects, and literal arrays/dictionaries passed as keyword arguments.

## Control Flow
Evaluation is declarative but ordered: Meson executes top-level statements, binds variables, enters any conditionals or subdirectories, then registers targets and tests. Visible branch/control constructs are `foreach`, `if`, `testcase`, `elif`; declared targets/tests include no direct targets in this file.

## Dependencies
External or Meson-level dependencies named here are no explicit external dependencies. Sibling source references are `proc.rs`, `stuff.rs`, `prog.c`. The file also depends on the Meson interpreter and the compiler/toolchain selected by the fixture family.

## Integration Points
This file integrates with Meson's test harness through the targets, dependency objects, subdirectories, and test entries it declares. Downstream integration points are the generated Ninja/build backend graph, Meson introspection data, and any `test.json` expectations for the same fixture directory.

## Risks
install paths and install tags can regress independently of compilation.

## Test/Build Signals
registered `test()` entries run under `meson test` and negative configure cases must emit the expected diagnostic. A useful validation signal is that `meson setup` and `meson test` for the specific fixture complete with the expected skip/fail behavior for the current platform.
