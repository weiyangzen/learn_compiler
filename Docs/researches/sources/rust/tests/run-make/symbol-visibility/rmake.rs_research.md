# Research: sources/rust/tests/run-make/symbol-visibility/rmake.rs

## Purpose
It drives `symbol-visibility` with `rustc`, `run`, `ar`, setting up commands and assertions that exercise the compiler/test behavior represented by the sibling fixtures. The source is 171 line(s), so the report treats both content and fixture placement as meaningful.

## Important APIs/Data Structures
- Rust functions/entry points declared here: `main`, `symbols_check`, `has_symbol`.
- Named types/constants/statics include `SymbolCheckType`.
- Imports or extern crates visible in the file: `run_make_support::object::read::Object`, `run_make_support::{bin_name, dynamic_lib_name, is_windows_msvc, object, regex, rfs, rustc}`.
- Compiler/test-facing attributes include `no_mangle`, `track_caller`, `derive(Clone, Copy)`.
- Macro invocations visible in the file include `assert_eq!`.

## Control Flow
- The harness issues helper commands in this file, notably `rustc`, `run`, `bin_name`, `dynamic_lib_name`.
- Command builders are configured through chained calls such as `arg`, `input`, `run`, `crate_name`, `crate_type`.
- The scripted flow references listed local inputs: `an_rlib.rs`, `a_cdylib.rs`, `a_rust_dylib.rs`, `a_proc_macro.rs`, `an_executable.rs`.
- Execution is declarative and sequential through the `run-make-support` command API; assertions at the end of command chains define pass/fail behavior.

## Dependencies
- Listed-file dependencies/references: `sources/rust/tests/run-make/symbol-visibility/an_rlib.rs`, `sources/rust/tests/run-make/symbol-visibility/a_cdylib.rs`, `sources/rust/tests/run-make/symbol-visibility/a_rust_dylib.rs`, `sources/rust/tests/run-make/symbol-visibility/a_proc_macro.rs`, `sources/rust/tests/run-make/symbol-visibility/an_executable.rs`.
- Rust imports/extern crates: `run_make_support::object::read::Object`, `run_make_support::{bin_name, dynamic_lib_name, is_windows_msvc, object, regex, rfs, rustc}`.
- The harness depends on the run-make support crate APIs visible through its imports and helper calls.
- Tool dependency signaled in source text: `rustc`.
- Compiler behavior is influenced by attributes such as `no_mangle`, `track_caller`, `derive(Clone, Copy)`.

## Integration Points
- This file is the orchestration point for `symbol-visibility` and integrates sibling fixtures into compiler, rustdoc, linker, or runtime checks.
- It names listed sibling inputs including `an_rlib.rs`, `a_cdylib.rs`, `a_rust_dylib.rs`, `a_proc_macro.rs`, `an_executable.rs`.

## Risks
- Harness assertions can be sensitive to diagnostic wording, output ordering, host platform, and tool availability.
- Target/platform conditionals or explicit target choices can make the test behave differently across builders.
- String-matching assertions may need updates when compiler or rustdoc messages change without semantic regressions.

## Test/Build Signals
- Build/test signals are the explicit command invocations `rustc`, `run`, `bin_name`, `dynamic_lib_name` and their configured expectations.
- The source contains `run()`, indicating output, exit-status, failure-mode, or filecheck validation.
