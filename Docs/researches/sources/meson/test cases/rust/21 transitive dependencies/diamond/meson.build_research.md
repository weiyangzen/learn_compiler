# Research: sources/meson/test cases/rust/21 transitive dependencies/diamond/meson.build

## Purpose
This Meson DSL file drives the `21 transitive dependencies/diamond` fixture in the `rust` Meson test family. This file is a nested build fragment rather than the fixture root. Its role is to describe the build graph, dependency probes, generated artifacts, and test registrations that Meson's own test runner should exercise.

## Important APIs/Data Structures
Important Meson APIs and methods visible here are `static_library`, `shared_library`. Assigned build variables include `libc1`, `libr1`, `libr2`, `libr3`, `libr1_whole`, `libr2_whole`, `libr3_whole`. The important data structures are Meson dependency objects, target objects, include-directory objects, generated-file objects, and literal arrays/dictionaries passed as keyword arguments.

## Control Flow
Evaluation is declarative but ordered: Meson executes top-level statements, binds variables, enters any conditionals or subdirectories, then registers targets and tests. Visible branch/control constructs are no explicit conditionals; declared targets/tests include `c1`, `r1`, `r2`, `r3`, `r1+whole`, `r2+whole`, `r3+whole`, `r3-installed`, `main`, `main-whole`, `main-installed`.

## Dependencies
External or Meson-level dependencies named here are no explicit external dependencies. Sibling source references are `func.c`, `r1.rs`, `r2.rs`, `r3.rs`, `main.c`. The file also depends on the Meson interpreter and the compiler/toolchain selected by the fixture family.

## Integration Points
This file integrates with Meson's test harness through the targets, dependency objects, subdirectories, and test entries it declares. Downstream integration points are the generated Ninja/build backend graph, Meson introspection data, and any `test.json` expectations for the same fixture directory.

## Risks
install paths and install tags can regress independently of compilation.

## Test/Build Signals
target creation must appear in Meson's introspection/build output. A useful validation signal is that `meson setup` and `meson test` for the specific fixture complete with the expected skip/fail behavior for the current platform.
