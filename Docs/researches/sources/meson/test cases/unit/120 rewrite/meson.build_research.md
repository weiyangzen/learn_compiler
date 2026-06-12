# Research: sources/meson/test cases/unit/120 rewrite/meson.build

## Purpose
This Meson DSL file drives the `120 rewrite` fixture in the `unit` Meson test family. Project metadata is declared in this file. Its role is to describe the build graph, dependency probes, generated artifacts, and test registrations that Meson's own test runner should exercise.

## Important APIs/Data Structures
Important Meson APIs and methods visible here are `project`, `join`, `dependency`, `declare_dependency`, `cppcoro_dep.partial_dependency`, `partial_dependency`, `cppcoro_dep.get_variable`, `meson.get_compiler`, `get_option`, `cpp_compiler.find_library`, `assert`, `not`, `configuration_data`, `conf.set`, `conf.get`, `format`, `name.to_upper`, `message`, plus 1 more. Assigned build variables include `cppcoro_dep`, `cppcoro`, `cpp_compiler`, `mfc`, `exe1`, `exe2`, `exe3`, `w`, `d`, `hw`, `one`, `components`, `conf`, `sources_to_compile`, `items`, `result`, `single_quote`, `string_escapes`, plus 2 more. The important data structures are Meson dependency objects, target objects, include-directory objects, generated-file objects, and literal arrays/dictionaries passed as keyword arguments.

## Control Flow
Evaluation is declarative but ordered: Meson executes top-level statements, binds variables, enters any conditionals or subdirectories, then registers targets and tests. Visible branch/control constructs are `if`, `foreach`, `elif`; declared targets/tests include no direct targets in this file.

## Dependencies
External or Meson-level dependencies named here are `andreasbuhr-cppcoro-cppcoro`. Sibling source references are `foo.c`, `bar.c`, `baz.c`. The file also depends on the Meson interpreter and the compiler/toolchain selected by the fixture family.

## Integration Points
This file integrates with Meson's test harness through the targets, dependency objects, subdirectories, and test entries it declares. Downstream integration points are the generated Ninja/build backend graph, Meson introspection data, and any `test.json` expectations for the same fixture directory.

## Risks
dependency discovery and fallback ordering can change behavior between host machines.

## Test/Build Signals
successful `meson setup` is the primary signal for this fragment. A useful validation signal is that `meson setup` and `meson test` for the specific fixture complete with the expected skip/fail behavior for the current platform.
