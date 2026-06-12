# Research: sources/meson/test cases/osx/2 library versions/meson.build

## Purpose
This Meson DSL file drives the `2 library versions` fixture in the `osx` Meson test family. Project metadata is declared in this file. Its role is to describe the build graph, dependency probes, generated artifacts, and test registrations that Meson's own test runner should exercise.

## Important APIs/Data Structures
Important Meson APIs and methods visible here are `project`, `run_command`, `find_program`, `stdout`, `strip`, `dependency`, `zlib_dep.found`, `zlib_dep.type_name`, `zlib_dep.get_pkgconfig_variable`, `shared_library`, `custom_target`, `test`, `executable`, `meson.current_build_dir`, `shared_module`. Assigned build variables include `required`, `zlib_dep`, `build_rpath`, `some`, `noversion`, `onlyversion`, `onlysoversion`, `out`. The important data structures are Meson dependency objects, target objects, include-directory objects, generated-file objects, and literal arrays/dictionaries passed as keyword arguments.

## Control Flow
Evaluation is declarative but ordered: Meson executes top-level statements, binds variables, enters any conditionals or subdirectories, then registers targets and tests. Visible branch/control constructs are `if`; declared targets/tests include `manuallink1`, `manuallink2`, `manuallink3`, `manuallink4`, `some`, `noversion`, `onlyversion`, `onlysoversion`, `intver`, `stringver`, `stringlistver`, `intstringver`, `stringlistvers`, `module`, `library-dependency-hack`, `manually linked 1`, `manually linked 2`, `manually linked 3`, plus 1 more.

## Dependencies
External or Meson-level dependencies named here are `zlib`, `require_pkgconfig.py`. Sibling source references are `require_pkgconfig.py`, `lib.c`, `exe.orig.c`, `exe.c`. The file also depends on the Meson interpreter and the compiler/toolchain selected by the fixture family.

## Integration Points
This file integrates with Meson's test harness through the targets, dependency objects, subdirectories, and test entries it declares. Downstream integration points are the generated Ninja/build backend graph, Meson introspection data, and any `test.json` expectations for the same fixture directory.

## Risks
dependency discovery and fallback ordering can change behavior between host machines, install paths and install tags can regress independently of compilation, generated-file and external-program ordering must be preserved, and platform guards make coverage dependent on OS and compiler identity.

## Test/Build Signals
registered `test()` entries run under `meson test` and target creation must appear in Meson's introspection/build output. A useful validation signal is that `meson setup` and `meson test` for the specific fixture complete with the expected skip/fail behavior for the current platform.
