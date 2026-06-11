# Research: sources/mold/third-party/rust-demangle/Cargo.lock

Source group: `group-007393-4caf029903d1`
Grouped report: `Docs/researches/groups/group-007393-4caf029903d1_research.md`

## `sources/mold/third-party/rust-demangle/Cargo.lock`
Purpose: locks the Rust test-harness dependency graph for the C demangler validation workspace.

Important symbols/configuration: pins `cc 1.0.73` and `rustc-demangle 0.1.21`; workspace package is `rust-demangle-c-test-harness`.

Dependencies/integration: supports reproducible Cargo builds for the Rust-side comparison harness.

Risks/study notes: no runtime logic here; version skew versus upstream `rustc-demangle` affects expected test behavior.
