# Research: sources/meson/test cases/unit/27 pkgconfig usage/dependency/meson.build

## Purpose
This Meson DSL file drives the `27 pkgconfig usage/dependency` fixture in the `unit` Meson test family. Project metadata is declared in this file. Its role is to describe the build graph, dependency probes, generated artifacts, and test registrations that Meson's own test runner should exercise.

## Important APIs/Data Structures
Important Meson APIs and methods visible here are `project`, `dependency`, `import`, `static_library`, `declare_dependency`, `shared_library`, `install_headers`, `pkgconfig.generate`, `meson.project_version`. Assigned build variables include `glib_dep`, `pkgconfig`, `intlib`, `intdep`, `lib`. The important data structures are Meson dependency objects, target objects, include-directory objects, generated-file objects, and literal arrays/dictionaries passed as keyword arguments.

## Control Flow
Evaluation is declarative but ordered: Meson executes top-level statements, binds variables, enters any conditionals or subdirectories, then registers targets and tests. Visible branch/control constructs are no explicit conditionals; declared targets/tests include `libpkgdep-int`, `pkgdep`.

## Dependencies
External or Meson-level dependencies named here are `glib-2.0`, `pkgconfig`. Sibling source references are `privatelib.c`, `pkgdep.c`, `pkgdep.h`. The file also depends on the Meson interpreter and the compiler/toolchain selected by the fixture family.

## Integration Points
This file integrates with Meson's test harness through the targets, dependency objects, subdirectories, and test entries it declares. Downstream integration points are the generated Ninja/build backend graph, Meson introspection data, and any `test.json` expectations for the same fixture directory.

## Risks
dependency discovery and fallback ordering can change behavior between host machines and install paths and install tags can regress independently of compilation.

## Test/Build Signals
target creation must appear in Meson's introspection/build output. A useful validation signal is that `meson setup` and `meson test` for the specific fixture complete with the expected skip/fail behavior for the current platform.
