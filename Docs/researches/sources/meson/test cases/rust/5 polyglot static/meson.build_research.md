# Research: sources/meson/test cases/rust/5 polyglot static/meson.build

## Purpose
This Meson DSL file drives the `5 polyglot static` fixture in the `rust` Meson test family. Project metadata is declared in this file. It also contains Meson negative-test blocks that assert configuration-time diagnostics. Its role is to describe the build graph, dependency probes, generated artifacts, and test registrations that Meson's own test runner should exercise.

## Important APIs/Data Structures
Important Meson APIs and methods visible here are `project`, `static_library`, `expect_error`, `executable`, `test`, `find_program`. Assigned build variables include `r`, `l`, `e`, `r2`, `l2`, `e2`. The important data structures are Meson dependency objects, target objects, include-directory objects, generated-file objects, and literal arrays/dictionaries passed as keyword arguments.

## Control Flow
Evaluation is declarative but ordered: Meson executes top-level statements, binds variables, enters any conditionals or subdirectories, then registers targets and tests. Visible branch/control constructs are `testcase`; declared targets/tests include `prog`, `prog2`, `stuff`, `clib`, `stuff2`, `clib2`, `polyglottest`, `overflow-checks`.

## Dependencies
External or Meson-level dependencies named here are `overflow_size_checks.py`. Sibling source references are `stuff.rs`, `clib.c`, `prog.c`, `overflow_size_checks.py`. The file also depends on the Meson interpreter and the compiler/toolchain selected by the fixture family.

## Integration Points
This file integrates with Meson's test harness through the targets, dependency objects, subdirectories, and test entries it declares. Downstream integration points are the generated Ninja/build backend graph, Meson introspection data, and any `test.json` expectations for the same fixture directory.

## Risks
dependency discovery and fallback ordering can change behavior between host machines, install paths and install tags can regress independently of compilation, and generated-file and external-program ordering must be preserved.

## Test/Build Signals
registered `test()` entries run under `meson test`, negative configure cases must emit the expected diagnostic, and target creation must appear in Meson's introspection/build output. A useful validation signal is that `meson setup` and `meson test` for the specific fixture complete with the expected skip/fail behavior for the current platform.
