# Research: sources/mold/third-party/rust-demangle/Cargo.toml

Source group: `group-007393-4caf029903d1`
Grouped report: `Docs/researches/groups/group-007393-4caf029903d1_research.md`

## `sources/mold/third-party/rust-demangle/Cargo.toml`
Purpose: defines a Cargo workspace whose only member/default member is `test-harness`.

Important symbols/configuration: minimal `[workspace]` stanza with `members` and `default-members`.

Dependencies/integration: makes the C demangler test harness build as a standalone Rust workspace.

Risks/study notes: intentionally tiny; all real build/test behavior lives in `test-harness`.
