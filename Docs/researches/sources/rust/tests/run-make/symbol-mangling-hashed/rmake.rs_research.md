# Research: sources/rust/tests/run-make/symbol-mangling-hashed/rmake.rs

## Purpose
It drives `symbol-mangling-hashed` with `rustc`, `cc`, `run`, `ar`, setting up commands and assertions that exercise the compiler/test behavior represented by the sibling fixtures. The source is 108 line(s), so the report treats both content and fixture placement as meaningful.

## Important APIs/Data Structures
- Rust functions/entry points declared here: `main`.
- Imports or extern crates visible in the file: `run_make_support::symbols::exported_dynamic_symbol_names`, `run_make_support::{bin_name, cwd, dynamic_lib_name, is_darwin, object, rfs, run, rustc}`.
- Macro invocations visible in the file include `macro_rules!`, `concat!`, `println!`, `panic!`, `eprintln!`, `adjust_symbol_prefix!`.

## Control Flow
- The harness issues helper commands in this file, notably `rustc`, `run`, `bin_name`, `dynamic_lib_name`.
- Command builders are configured through chained calls such as `input`, `arg`, `metadata`, `run`, `library_search_path`.
- The scripted flow references listed local inputs: `hashed_dylib.rs`, `hashed_rlib.rs`, `default_dylib.rs`, `default_bin.rs`.
- Execution is declarative and sequential through the `run-make-support` command API; assertions at the end of command chains define pass/fail behavior.

## Dependencies
- Listed-file dependencies/references: `sources/rust/tests/run-make/symbol-mangling-hashed/hashed_dylib.rs`, `sources/rust/tests/run-make/symbol-mangling-hashed/hashed_rlib.rs`, `sources/rust/tests/run-make/symbol-mangling-hashed/default_dylib.rs`, `sources/rust/tests/run-make/symbol-mangling-hashed/default_bin.rs`.
- Rust imports/extern crates: `run_make_support::symbols::exported_dynamic_symbol_names`, `run_make_support::{bin_name, cwd, dynamic_lib_name, is_darwin, object, rfs, run, rustc}`.
- The harness depends on the run-make support crate APIs visible through its imports and helper calls.
- Tool dependency signaled in source text: `rustc`.
- Tool dependency signaled in source text: `cc`.

## Integration Points
- This file is the orchestration point for `symbol-mangling-hashed` and integrates sibling fixtures into compiler, rustdoc, linker, or runtime checks.
- It names listed sibling inputs including `hashed_dylib.rs`, `hashed_rlib.rs`, `default_dylib.rs`, `default_bin.rs`.

## Risks
- Harness assertions can be sensitive to diagnostic wording, output ordering, host platform, and tool availability.
- Target/platform conditionals or explicit target choices can make the test behave differently across builders.
- String-matching assertions may need updates when compiler or rustdoc messages change without semantic regressions.

## Test/Build Signals
- Build/test signals are the explicit command invocations `rustc`, `run`, `bin_name`, `dynamic_lib_name` and their configured expectations.
- The source contains `run()`, indicating output, exit-status, failure-mode, or filecheck validation.
