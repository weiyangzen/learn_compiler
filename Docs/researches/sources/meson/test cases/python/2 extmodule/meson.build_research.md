# Research: sources/meson/test cases/python/2 extmodule/meson.build

## Purpose
This Meson DSL file drives the `2 extmodule` fixture in the `python` Meson test family. Project metadata is declared in this file. Its role is to describe the build graph, dependency probes, generated artifacts, and test registrations that Meson's own test runner should exercise.

## Important APIs/Data Structures
Important Meson APIs and methods visible here are `project`, `meson.backend`, `error`, `import`, `py_mod.find_installation`, `get_option`, `py.dependency`, `py_dep.found`, `subdir`, `configure_file`, `test`, `py.install_sources`, `install_subdir`, `py.get_install_dir`, `py2.install_sources`, `py2.get_install_dir`, `dependency`, `py3_pkg_dep.found`, plus 7 more. Assigned build variables include `py_mod`, `py`, `py2`, `py_dep`, `blaster`, `py3_pkg_dep`, `py3_dep_majver`, `python_lib_dir`. The important data structures are Meson dependency objects, target objects, include-directory objects, generated-file objects, and literal arrays/dictionaries passed as keyword arguments.

## Control Flow
Evaluation is declarative but ordered: Meson executes top-level statements, binds variables, enters any conditionals or subdirectories, then registers targets and tests. Visible branch/control constructs are `if`, `subdir`; declared targets/tests include `extmod`.

## Dependencies
External or Meson-level dependencies named here are `python3`, `python`. Sibling source references are `blaster.py.in`, `blaster.py`. The file also depends on the Meson interpreter and the compiler/toolchain selected by the fixture family.

## Integration Points
This file integrates with Meson's test harness through the targets, dependency objects, subdirectories, and test entries it declares. Downstream integration points are the generated Ninja/build backend graph, Meson introspection data, and any `test.json` expectations for the same fixture directory.

## Risks
dependency discovery and fallback ordering can change behavior between host machines and install paths and install tags can regress independently of compilation.

## Test/Build Signals
registered `test()` entries run under `meson test` and target creation must appear in Meson's introspection/build output. A useful validation signal is that `meson setup` and `meson test` for the specific fixture complete with the expected skip/fail behavior for the current platform.
