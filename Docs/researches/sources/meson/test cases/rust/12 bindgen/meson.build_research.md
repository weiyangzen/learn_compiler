# Research: sources/meson/test cases/rust/12 bindgen/meson.build

## Purpose
This Meson DSL file drives the `12 bindgen` fixture in the `rust` Meson test family. Project metadata is declared in this file. It also contains Meson negative-test blocks that assert configuration-time diagnostics. Its role is to describe the build graph, dependency probes, generated artifacts, and test registrations that Meson's own test runner should exercise.

## Important APIs/Data Structures
Important Meson APIs and methods visible here are `project`, `find_program`, `prog_bindgen.found`, `error`, `meson.get_compiler`, `get_id`, `add_project_arguments`, `add_global_arguments`, `run_command`, `result.returncode`, `import`, `expect_error`, `rust.bindgen`, `include_directories`, `static_library`, `configure_file`, `executable`, `test`, plus 8 more. Assigned build variables include `prog_bindgen`, `cc_id`, `compiler_specific_args`, `result`, `rust`, `inc`, `c_lib`, `gen`, `f`, `rust_bin`, `gen_rs`, `rust_bin2`, `gen3`, `c_inline_wrapper`, `rust_bin3`, `gp`, `gp_lib`, `gp_exe`, plus 5 more. The important data structures are Meson dependency objects, target objects, include-directory objects, generated-file objects, and literal arrays/dictionaries passed as keyword arguments.

## Control Flow
Evaluation is declarative but ordered: Meson executes top-level statements, binds variables, enters any conditionals or subdirectories, then registers targets and tests. Visible branch/control constructs are `if`, `elif`, `testcase`, `subdir`; declared targets/tests include `rust_bin`, `rust_bin2`, `rust_bin3`, `gp_exe`, `cpp_exe`, `clib`, `c_wrapper`, `gp_lib`, `cpplib-static`, `cpplib`, `main`, `generated header`, `static inline wrapper`, `global and project arguments`, `cpp`.

## Dependencies
External or Meson-level dependencies named here are `bindgen`, `unstable-rust`. Sibling source references are `include/other.h`, `other.rs`, `src/source.c`, `src/header.h`, `header.rs`, `src/main.rs`, `main.rs`, `gen.rs`, `src/main2.rs`, `main2.rs`, `src/header3.h`, `header3.rs`, `header3.c`, `src/main3.rs`, `main3.rs`, `src/global-project.h`, `global-project.rs`, `src/global.c`, plus 11 more. The file also depends on the Meson interpreter and the compiler/toolchain selected by the fixture family.

## Integration Points
This file integrates with Meson's test harness through the targets, dependency objects, subdirectories, and test entries it declares. Downstream integration points are the generated Ninja/build backend graph, Meson introspection data, and any `test.json` expectations for the same fixture directory.

## Risks
dependency discovery and fallback ordering can change behavior between host machines, generated-file and external-program ordering must be preserved, and platform guards make coverage dependent on OS and compiler identity.

## Test/Build Signals
registered `test()` entries run under `meson test`, negative configure cases must emit the expected diagnostic, and target creation must appear in Meson's introspection/build output. A useful validation signal is that `meson setup` and `meson test` for the specific fixture complete with the expected skip/fail behavior for the current platform.
