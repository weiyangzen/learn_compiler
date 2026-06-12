# Research: sources/rust/tests/run-make/symbols-all-mangled/rmake.rs

## Purpose
It drives `symbols-all-mangled` with `rustc`, `run`, `ar`, `nm`, `diff`, setting up commands and assertions that exercise the compiler/test behavior represented by the sibling fixtures. The source is 90 line(s), so the report treats both content and fixture placement as meaningful.

## Important APIs/Data Structures
- Rust functions/entry points declared here: `main`, `symbols_check_archive`, `symbols_check`, `strip_underscore_if_apple`.
- Imports or extern crates visible in the file: `run_make_support::object::read::{Object, ObjectSymbol}`, `run_make_support::{bin_name, dynamic_lib_name, object, rfs, rustc, static_lib_name}`.
- Macro invocations visible in the file include `panic!`, `cfg!`.

## Control Flow
- The harness issues helper commands in this file, notably `rustc`, `run`, `bin_name`, `static_lib_name`, `dynamic_lib_name`.
- Command builders are configured through chained calls such as `crate_type`, `input`, `run`.
- The scripted flow references listed local inputs: `a_lib.rs`, `an_executable.rs`.
- Execution is declarative and sequential through the `run-make-support` command API; assertions at the end of command chains define pass/fail behavior.

## Dependencies
- Listed-file dependencies/references: `sources/rust/tests/run-make/symbols-all-mangled/a_lib.rs`, `sources/rust/tests/run-make/symbols-all-mangled/an_executable.rs`.
- Rust imports/extern crates: `run_make_support::object::read::{Object, ObjectSymbol}`, `run_make_support::{bin_name, dynamic_lib_name, object, rfs, rustc, static_lib_name}`.
- The harness depends on the run-make support crate APIs visible through its imports and helper calls.
- Tool dependency signaled in source text: `rustc`.

## Integration Points
- This file is the orchestration point for `symbols-all-mangled` and integrates sibling fixtures into compiler, rustdoc, linker, or runtime checks.
- It names listed sibling inputs including `a_lib.rs`, `an_executable.rs`.

## Risks
- Harness assertions can be sensitive to diagnostic wording, output ordering, host platform, and tool availability.
- Target/platform conditionals or explicit target choices can make the test behave differently across builders.
- String-matching assertions may need updates when compiler or rustdoc messages change without semantic regressions.

## Test/Build Signals
- Build/test signals are the explicit command invocations `rustc`, `run`, `bin_name`, `static_lib_name`, `dynamic_lib_name` and their configured expectations.
- The source contains `run()`, indicating output, exit-status, failure-mode, or filecheck validation.
