# Research: sources/meson/test cases/rust/41 shared-lib-no-static-libc/meson.build

## Purpose
This Meson DSL file drives the `41 shared-lib-no-static-libc` fixture in the `rust` Meson test family. Project metadata is declared in this file. Its role is to describe the build graph, dependency probes, generated artifacts, and test registrations that Meson's own test runner should exercise.

## Important APIs/Data Structures
Important Meson APIs and methods visible here are `project`, `add_languages`, `error`, `static_library`, `shared_library`, `executable`, `test`. Assigned build variables include `rust_lib`, `shared`, `exe`. The important data structures are Meson dependency objects, target objects, include-directory objects, generated-file objects, and literal arrays/dictionaries passed as keyword arguments.

## Control Flow
Evaluation is declarative but ordered: Meson executes top-level statements, binds variables, enters any conditionals or subdirectories, then registers targets and tests. Visible branch/control constructs are `if`; declared targets/tests include `exe`, `hello`, `hello_shared`, `no-embedded-libc`.

## Dependencies
External or Meson-level dependencies named here are no explicit external dependencies. Sibling source references are `lib.rs`, `shim.c`, `main.c`. The file also depends on the Meson interpreter and the compiler/toolchain selected by the fixture family.

## Integration Points
This file integrates with Meson's test harness through the targets, dependency objects, subdirectories, and test entries it declares. Downstream integration points are the generated Ninja/build backend graph, Meson introspection data, and any `test.json` expectations for the same fixture directory.

## Risks
install paths and install tags can regress independently of compilation and platform guards make coverage dependent on OS and compiler identity.

## Test/Build Signals
registered `test()` entries run under `meson test` and target creation must appear in Meson's introspection/build output. A useful validation signal is that `meson setup` and `meson test` for the specific fixture complete with the expected skip/fail behavior for the current platform.
