# Research: sources/rust/tests/run-make/symlinked-extern/rmake.rs

## Purpose
It drives `symlinked-extern` with `rustc`, `cc`, `run`, `ar`, `diff`, setting up commands and assertions that exercise the compiler/test behavior represented by the sibling fixtures. The source is 22 line(s), so the report treats both content and fixture placement as meaningful.

## Important APIs/Data Structures
- Rust functions/entry points declared here: `main`.
- Imports or extern crates visible in the file: `run_make_support::{cwd, path, rfs, rustc}`.

## Control Flow
- The harness issues helper commands in this file, notably `rustc`, `run`.
- Command builders are configured through chained calls such as `input`, `run`, `library_search_path`, `extern_`.
- The scripted flow references listed local inputs: `foo.rs`, `bar.rs`, `baz.rs`.
- Execution is declarative and sequential through the `run-make-support` command API; assertions at the end of command chains define pass/fail behavior.

## Dependencies
- Listed-file dependencies/references: `sources/rust/tests/run-make/symlinked-extern/foo.rs`, `sources/rust/tests/run-make/symlinked-extern/bar.rs`, `sources/rust/tests/run-make/symlinked-extern/baz.rs`.
- Rust imports/extern crates: `run_make_support::{cwd, path, rfs, rustc}`.
- The harness depends on the run-make support crate APIs visible through its imports and helper calls.
- Tool dependency signaled in source text: `rustc`.
- Tool dependency signaled in source text: `cc`.

## Integration Points
- This file is the orchestration point for `symlinked-extern` and integrates sibling fixtures into compiler, rustdoc, linker, or runtime checks.
- It names listed sibling inputs including `foo.rs`, `bar.rs`, `baz.rs`.
- It participates in linker selection or link-artifact validation.

## Risks
- Harness assertions can be sensitive to diagnostic wording, output ordering, host platform, and tool availability.

## Test/Build Signals
- Build/test signals are the explicit command invocations `rustc`, `run` and their configured expectations.
- The source contains `run()`, indicating output, exit-status, failure-mode, or filecheck validation.
