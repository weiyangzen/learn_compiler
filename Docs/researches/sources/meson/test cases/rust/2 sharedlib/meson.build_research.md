# Research: sources/meson/test cases/rust/2 sharedlib/meson.build

## Purpose
This Meson DSL file drives the `2 sharedlib` fixture in the `rust` Meson test family. Project metadata is declared in this file. Its role is to describe the build graph, dependency probes, generated artifacts, and test registrations that Meson's own test runner should exercise.

## Important APIs/Data Structures
Important Meson APIs and methods visible here are `project`, `meson.get_compiler`, `subdir`, `static_library`, `host_machine.system`, `rustc.has_link_argument`, `import`, `copyfile`, `ct_map.full_path`, `shared_library`, `executable`, `build_machine.system`, `find_program`, `test`. Assigned build variables include `rustc`, `s`, `ct_map`, `vflag`, `rustl`, `e`, `rustup`. The important data structures are Meson dependency objects, target objects, include-directory objects, generated-file objects, and literal arrays/dictionaries passed as keyword arguments.

## Control Flow
Evaluation is declarative but ordered: Meson executes top-level statements, binds variables, enters any conditionals or subdirectories, then registers targets and tests. Visible branch/control constructs are `subdir`, `if`; declared targets/tests include `prog`, `static`, `stuff`, `linktest`.

## Dependencies
External or Meson-level dependencies named here are `rustup`, `fs`. Sibling source references are `value.c`, `stuff.rs`, `prog.rs`. The file also depends on the Meson interpreter and the compiler/toolchain selected by the fixture family.

## Integration Points
This file integrates with Meson's test harness through the targets, dependency objects, subdirectories, and test entries it declares. Downstream integration points are the generated Ninja/build backend graph, Meson introspection data, and any `test.json` expectations for the same fixture directory.

## Risks
dependency discovery and fallback ordering can change behavior between host machines, install paths and install tags can regress independently of compilation, generated-file and external-program ordering must be preserved, and platform guards make coverage dependent on OS and compiler identity.

## Test/Build Signals
registered `test()` entries run under `meson test` and target creation must appear in Meson's introspection/build output. A useful validation signal is that `meson setup` and `meson test` for the specific fixture complete with the expected skip/fail behavior for the current platform.
