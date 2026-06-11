# Research: sources/mold/third-party/rust-demangle/test-harness/Cargo.toml

Source group: `group-007393-4caf029903d1`
Grouped report: `Docs/researches/groups/group-007393-4caf029903d1_research.md`

## `sources/mold/third-party/rust-demangle/test-harness/Cargo.toml`
Purpose: defines the Rust crate that builds/tests the C demangler against Rust’s canonical `rustc-demangle`.

Important symbols/configuration: package metadata is minimal; `[lib]` disables doctests and lib tests; depends on `rustc-demangle` and build-depends on `cc`.

Dependencies/integration: this crate is the bridge between Cargo test infrastructure and the C source.

Risks/study notes: compatibility is intentionally pegged to a specific upstream crate version.
