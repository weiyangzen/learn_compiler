# Research: sources/rust/tests/run-make/share-generics-dylib/rmake.rs

## Purpose
It drives `share-generics-dylib` with `rustc`, `run`, `ar`, setting up commands and assertions that exercise the compiler/test behavior represented by the sibling fixtures. The source is 34 line(s), so the report treats both content and fixture placement as meaningful.

## Important APIs/Data Structures
- Rust functions/entry points declared here: `main`, `compile`.
- Imports or extern crates visible in the file: `run_make_support::rustc`.

## Control Flow
- The harness issues helper commands in this file, notably `rustc`, `run`.
- Command builders are configured through chained calls such as `input`, `crate_type`, `args`, `run`.
- The scripted flow references listed local inputs: `instance_provider_a.rs`, `instance_provider_b.rs`, `instance_user_dylib.rs`, `instance_user_a_rlib.rs`, `instance_user_b_rlib.rs`, `linked_leaf.rs`.
- Execution is declarative and sequential through the `run-make-support` command API; assertions at the end of command chains define pass/fail behavior.

## Dependencies
- Listed-file dependencies/references: `sources/rust/tests/run-make/share-generics-dylib/instance_provider_a.rs`, `sources/rust/tests/run-make/share-generics-dylib/instance_provider_b.rs`, `sources/rust/tests/run-make/share-generics-dylib/instance_user_dylib.rs`, `sources/rust/tests/run-make/share-generics-dylib/instance_user_a_rlib.rs`, `sources/rust/tests/run-make/share-generics-dylib/instance_user_b_rlib.rs`, `sources/rust/tests/run-make/share-generics-dylib/linked_leaf.rs`.
- Rust imports/extern crates: `run_make_support::rustc`.
- The harness depends on the run-make support crate APIs visible through its imports and helper calls.
- Tool dependency signaled in source text: `rustc`.

## Integration Points
- This file is the orchestration point for `share-generics-dylib` and integrates sibling fixtures into compiler, rustdoc, linker, or runtime checks.
- It names listed sibling inputs including `instance_provider_a.rs`, `instance_provider_b.rs`, `instance_user_dylib.rs`, `instance_user_a_rlib.rs`, `instance_user_b_rlib.rs`, `linked_leaf.rs`.

## Risks
- Harness assertions can be sensitive to diagnostic wording, output ordering, host platform, and tool availability.

## Test/Build Signals
- Build/test signals are the explicit command invocations `rustc`, `run` and their configured expectations.
- The source contains `run()`, indicating output, exit-status, failure-mode, or filecheck validation.
