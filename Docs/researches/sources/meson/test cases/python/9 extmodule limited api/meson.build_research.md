# Research: sources/meson/test cases/python/9 extmodule limited api/meson.build

## Purpose
This Meson DSL file drives the `9 extmodule limited api` fixture in the `python` Meson test family. Project metadata is declared in this file. Its role is to describe the build graph, dependency probes, generated artifacts, and test registrations that Meson's own test runner should exercise.

## Important APIs/Data Structures
Important Meson APIs and methods visible here are `project`, `import`, `py_mod.find_installation`, `py.get_variable`, `py.language_version`, `version_compare`, `error`, `py.extension_module`, `test`, `files`, `meson.current_build_dir`, `meson.current_source_dir`. Assigned build variables include `py_mod`, `py`, `ext_mod_limited`, `ext_mod`. The important data structures are Meson dependency objects, target objects, include-directory objects, generated-file objects, and literal arrays/dictionaries passed as keyword arguments.

## Control Flow
Evaluation is declarative but ordered: Meson executes top-level statements, binds variables, enters any conditionals or subdirectories, then registers targets and tests. Visible branch/control constructs are `if`; declared targets/tests include `load-test`.

## Dependencies
External or Meson-level dependencies named here are `python`. Sibling source references are `limited.c`, `not_limited.c`, `test_limited.py`. The file also depends on the Meson interpreter and the compiler/toolchain selected by the fixture family.

## Integration Points
This file integrates with Meson's test harness through the targets, dependency objects, subdirectories, and test entries it declares. Downstream integration points are the generated Ninja/build backend graph, Meson introspection data, and any `test.json` expectations for the same fixture directory.

## Risks
dependency discovery and fallback ordering can change behavior between host machines and install paths and install tags can regress independently of compilation.

## Test/Build Signals
registered `test()` entries run under `meson test` and target creation must appear in Meson's introspection/build output. A useful validation signal is that `meson setup` and `meson test` for the specific fixture complete with the expected skip/fail behavior for the current platform.
