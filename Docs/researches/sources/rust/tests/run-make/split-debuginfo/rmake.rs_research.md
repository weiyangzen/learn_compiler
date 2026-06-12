# Research: sources/rust/tests/run-make/split-debuginfo/rmake.rs

## Purpose
It drives `split-debuginfo` with `rustc`, `run`, `ar`, `diff`, setting up commands and assertions that exercise the compiler/test behavior represented by the sibling fixtures. The source is 1743 line(s), so the report treats both content and fixture placement as meaningful.

## Important APIs/Data Structures
- Rust functions/entry points declared here: `cli_value`, `dwo_out_filenames`, `cwd_filenames`, `dwo_out_dwo_filenames`, `cwd_dwo_filenames`, `cwd_object_filenames`, `assert_on`, `split_debuginfo`, `rustc`, `cross_crate_split_debuginfo`, `simple_split_debuginfo`, `check_path_remap`, `main`.
- Named types/constants/statics include `DebuginfoLevel`, `SplitDebuginfo`, `SplitDwarfKind`, `LinkerPluginLto`, `RemapPathPrefix`, `RemapPathScope`, `UnstableOptions`, `FileAssertions`, `RemapExpectation`.
- Module declarations include `windows_msvc_tests`, `darwin_tests`, `shared_linux_other_tests`.
- Imports or extern crates visible in the file: `std::collections::BTreeSet`, `run_make_support::rustc::Rustc`, `run_make_support::{ cwd, has_extension, is_darwin, is_windows, is_windows_msvc, llvm_dwarfdump, run_in_tmpdir, rustc, shallow_find_directories, shallow_find_files, uname, }`, `super::*`, `std::path::PathBuf`, `shared_linux_other_tests::CrossCrateTest`.
- Compiler/test-facing attributes include `derive(Debug, PartialEq, Copy, Clone)`, `derive(Debug, Clone)`, `track_caller`, `must_use`, `derive(PartialEq)`.
- Macro invocations visible in the file include `unreachable!`, `format!`, `assert!`, `println!`, `panic!`, `assert_eq!`, `Linux!`.

## Control Flow
- The harness issues helper commands in this file, notably `rustc`, `run`, `run_fail`.
- Command builders are configured through chained calls such as `input`, `run_fail`, `assert_stderr_contains`, `run`, `arg`, `crate_type`, `extern_`.
- The scripted flow references listed local inputs: `bar.rs`, `baz.rs`, `foo.rs`, `main.rs`.
- Execution is declarative and sequential through the `run-make-support` command API; assertions at the end of command chains define pass/fail behavior.

## Dependencies
- Listed-file dependencies/references: `sources/rust/tests/run-make/split-debuginfo/bar.rs`, `sources/rust/tests/run-make/split-debuginfo/baz.rs`, `sources/rust/tests/run-make/split-debuginfo/foo.rs`, `sources/rust/tests/run-make/split-debuginfo/main.rs`.
- Rust imports/extern crates: `std::collections::BTreeSet`, `run_make_support::rustc::Rustc`, `run_make_support::{ cwd, has_extension, is_darwin, is_windows, is_windows_msvc, llvm_dwarfdump, run_in_tmpdir, rustc, shallow_find_directories, shallow_find_files, uname, }`, `super::*`, `std::path::PathBuf`, `shared_linux_other_tests::CrossCrateTest`.
- The harness depends on the run-make support crate APIs visible through its imports and helper calls.
- Tool dependency signaled in source text: `rustc`.
- Tool dependency signaled in source text: `llvm-objdump`.
- Compiler behavior is influenced by attributes such as `derive(Debug, PartialEq, Copy, Clone)`, `derive(Debug, Clone)`, `track_caller`, `must_use`, `derive(PartialEq)`.

## Integration Points
- This file is the orchestration point for `split-debuginfo` and integrates sibling fixtures into compiler, rustdoc, linker, or runtime checks.
- It names listed sibling inputs including `bar.rs`, `baz.rs`, `foo.rs`, `main.rs`.
- It participates in linker selection or link-artifact validation.

## Risks
- Harness assertions can be sensitive to diagnostic wording, output ordering, host platform, and tool availability.
- Target/platform conditionals or explicit target choices can make the test behave differently across builders.
- String-matching assertions may need updates when compiler or rustdoc messages change without semantic regressions.

## Test/Build Signals
- Build/test signals are the explicit command invocations `rustc`, `run`, `run_fail` and their configured expectations.
- The source contains `assert_stderr_contains`, indicating output, exit-status, failure-mode, or filecheck validation.
- The source contains `run_fail`, indicating output, exit-status, failure-mode, or filecheck validation.
- The source contains `run()`, indicating output, exit-status, failure-mode, or filecheck validation.
