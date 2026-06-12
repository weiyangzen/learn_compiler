# Research: sources/rust/tests/run-make/used/rmake.rs

## Purpose
It drives `used` with `rustc`, `run`, `ar`, setting up commands and assertions that exercise the compiler/test behavior represented by the sibling fixtures. The source is 16 line(s), so the report treats both content and fixture placement as meaningful.

## Important APIs/Data Structures
- Rust functions/entry points declared here: `main`.
- Imports or extern crates visible in the file: `run_make_support::rustc`, `run_make_support::symbols::object_contains_any_symbol_substring`.
- Compiler/test-facing attributes include `used`.
- Macro invocations visible in the file include `assert!`.

## Control Flow
- The harness issues helper commands in this file, notably `rustc`, `run`.
- Command builders are configured through chained calls such as `emit`, `input`, `run`.
- The scripted flow references listed local inputs: `used.rs`.
- Execution is declarative and sequential through the `run-make-support` command API; assertions at the end of command chains define pass/fail behavior.

## Dependencies
- Listed-file dependencies/references: `sources/rust/tests/run-make/used/used.rs`.
- Rust imports/extern crates: `run_make_support::rustc`, `run_make_support::symbols::object_contains_any_symbol_substring`.
- The harness depends on the run-make support crate APIs visible through its imports and helper calls.
- Tool dependency signaled in source text: `rustc`.
- Compiler behavior is influenced by attributes such as `used`.

## Integration Points
- This file is the orchestration point for `used` and integrates sibling fixtures into compiler, rustdoc, linker, or runtime checks.
- It names listed sibling inputs including `used.rs`.
- It is part of a WebAssembly-oriented run-make scenario where object sections, imports, or exports are inspected.

## Risks
- Harness assertions can be sensitive to diagnostic wording, output ordering, host platform, and tool availability.
- Target/platform conditionals or explicit target choices can make the test behave differently across builders.
- String-matching assertions may need updates when compiler or rustdoc messages change without semantic regressions.

## Test/Build Signals
- Build/test signals are the explicit command invocations `rustc`, `run` and their configured expectations.
- The source contains `run()`, indicating output, exit-status, failure-mode, or filecheck validation.
