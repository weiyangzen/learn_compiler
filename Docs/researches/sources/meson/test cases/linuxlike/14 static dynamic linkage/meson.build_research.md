# Research: sources/meson/test cases/linuxlike/14 static dynamic linkage/meson.build

## Purpose
This Meson DSL file drives the `14 static dynamic linkage` fixture in the `linuxlike` Meson test family. Project metadata is declared in this file. Its role is to describe the build graph, dependency probes, generated artifacts, and test registrations that Meson's own test runner should exercise.

## Important APIs/Data Structures
Important Meson APIs and methods visible here are `project`, `host_machine.system`, `meson.get_compiler`, `cc.find_library`, `executable`, `test`, `find_program`, `exe_static.full_path`, `exe_dynamic.full_path`. Assigned build variables include `has_static`, `cc`, `z_default`, `z_static`, `z_dynamic`, `exe_default`, `exe_static`, `exe_dynamic`. The important data structures are Meson dependency objects, target objects, include-directory objects, generated-file objects, and literal arrays/dictionaries passed as keyword arguments.

## Control Flow
Evaluation is declarative but ordered: Meson executes top-level statements, binds variables, enters any conditionals or subdirectories, then registers targets and tests. Visible branch/control constructs are `if`; declared targets/tests include `main_default`, `main_static`, `main_dynamic`, `z`, `test default`, `test static`, `test dynamic`, `verify static linking`, `verify dynamic linking`.

## Dependencies
External or Meson-level dependencies named here are `verify_static.py`, `z`. Sibling source references are `main.c`, `verify_static.py`. The file also depends on the Meson interpreter and the compiler/toolchain selected by the fixture family.

## Integration Points
This file integrates with Meson's test harness through the targets, dependency objects, subdirectories, and test entries it declares. Downstream integration points are the generated Ninja/build backend graph, Meson introspection data, and any `test.json` expectations for the same fixture directory.

## Risks
dependency discovery and fallback ordering can change behavior between host machines, generated-file and external-program ordering must be preserved, and platform guards make coverage dependent on OS and compiler identity.

## Test/Build Signals
registered `test()` entries run under `meson test` and target creation must appear in Meson's introspection/build output. A useful validation signal is that `meson setup` and `meson test` for the specific fixture complete with the expected skip/fail behavior for the current platform.
