# Research: sources/meson/test cases/snippets/1 symbol visibility header/subprojects/sub/mylib/meson.build

## Purpose
This Meson DSL file drives the `1 symbol visibility header/subprojects/sub/mylib` fixture in the `snippets` Meson test family. This file is a nested build fragment rather than the fixture root. Its role is to describe the build graph, dependency probes, generated artifacts, and test registrations that Meson's own test runner should exercise.

## Important APIs/Data Structures
Important Meson APIs and methods visible here are `import`, `include_directories`, `snippets.symbol_visibility_header`, `install_headers`, `both_libraries`, `declare_dependency`, `mylib.get_static_lib`, `mylib.get_shared_lib`, `meson.override_dependency`, `pkg.generate`, `static_library`. Assigned build variables include `snippets`, `lib_incdir`, `lib_args`, `lib_static_args`, `h`, `mylib`, `mylib_sta_dep`, `mylib_sha_dep`, `libstaticonly`, `static_only_dep`. The important data structures are Meson dependency objects, target objects, include-directory objects, generated-file objects, and literal arrays/dictionaries passed as keyword arguments.

## Control Flow
Evaluation is declarative but ordered: Meson executes top-level statements, binds variables, enters any conditionals or subdirectories, then registers targets and tests. Visible branch/control constructs are no explicit conditionals; declared targets/tests include `static-only`, `mylib`.

## Dependencies
External or Meson-level dependencies named here are `mylib-sta`, `mylib-sha`, `static-only`, `snippets`. Sibling source references are `apiconfig.h`, `lib.h`, `lib.c`, `apiconfig-static-only.h`, `lib-static-only.h`, `lib-static-only.c`. The file also depends on the Meson interpreter and the compiler/toolchain selected by the fixture family.

## Integration Points
This file integrates with Meson's test harness through the targets, dependency objects, subdirectories, and test entries it declares. Downstream integration points are the generated Ninja/build backend graph, Meson introspection data, and any `test.json` expectations for the same fixture directory.

## Risks
dependency discovery and fallback ordering can change behavior between host machines and install paths and install tags can regress independently of compilation.

## Test/Build Signals
target creation must appear in Meson's introspection/build output. A useful validation signal is that `meson setup` and `meson test` for the specific fixture complete with the expected skip/fail behavior for the current platform.
