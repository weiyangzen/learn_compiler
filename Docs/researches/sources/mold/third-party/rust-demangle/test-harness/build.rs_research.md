# Research: sources/mold/third-party/rust-demangle/test-harness/build.rs

Source group: `group-007393-4caf029903d1`
Grouped report: `Docs/researches/groups/group-007393-4caf029903d1_research.md`

## `sources/mold/third-party/rust-demangle/test-harness/build.rs`
Purpose: compiles `../rust-demangle.c` into the Rust crate and wires Cargo rebuild triggers.

Important symbols/configuration: emits `cargo:rerun-if-changed` for the C file and header; `cc::Build` enforces C99, pedantic warnings, and `warnings_into_errors(true)`.

Dependencies/integration: central build glue between Cargo and the C implementation.

Risks/study notes: warning-as-error policy makes compiler-version differences visible quickly; useful for keeping the C port strict.
