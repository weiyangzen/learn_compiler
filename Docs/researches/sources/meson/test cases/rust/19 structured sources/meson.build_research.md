# Research: sources/meson/test cases/rust/19 structured sources/meson.build

## Purpose
This Meson DSL file drives the `19 structured sources` fixture in the `rust` Meson test family. Project metadata is declared in this file. Its role is to describe the build graph, dependency probes, generated artifacts, and test registrations that Meson's own test runner should exercise.

## Important APIs/Data Structures
Important Meson APIs and methods visible here are `project`, `configure_file`, `executable`, `structured_sources`, `custom_target`, `test`, `find_program`, `meson.current_build_dir`, `subdir`, `replace`. Assigned build variables include `foo_mod_rs`, `conf_file`, `ct`, `target`, `m_src`, `m_src2`. The important data structures are Meson dependency objects, target objects, include-directory objects, generated-file objects, and literal arrays/dictionaries passed as keyword arguments.

## Control Flow
Evaluation is declarative but ordered: Meson executes top-level statements, binds variables, enters any conditionals or subdirectories, then registers targets and tests. Visible branch/control constructs are `subdir`; declared targets/tests include `main_conf_file`, `main_custom_target`, `no_copy_target`, `copy-no-gen`, `copy-no-gen-with-non-rs`, `gen-no-copy`, `gen-no-copy-with-non-rust`, `foo.rs`, `no-copy`.

## Dependencies
External or Meson-level dependencies named here are `no_copy_test.py`. Sibling source references are `src/foo.rs.in`, `mod.rs`, `src/main.rs`, `foo.rs`, `gen.py`, `src2/main-unique.rs`, `src2/foo/mod.rs`, `no_copy_test.py`, `main-gen-copy.rs`, `priv.rs`, `include.rs`. The file also depends on the Meson interpreter and the compiler/toolchain selected by the fixture family.

## Integration Points
This file integrates with Meson's test harness through the targets, dependency objects, subdirectories, and test entries it declares. Downstream integration points are the generated Ninja/build backend graph, Meson introspection data, and any `test.json` expectations for the same fixture directory.

## Risks
dependency discovery and fallback ordering can change behavior between host machines and generated-file and external-program ordering must be preserved.

## Test/Build Signals
registered `test()` entries run under `meson test` and target creation must appear in Meson's introspection/build output. A useful validation signal is that `meson setup` and `meson test` for the specific fixture complete with the expected skip/fail behavior for the current platform.
