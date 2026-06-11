# Research: sources/mold/third-party/rust-demangle/test-harness/tests/top_level.rs

Source group: `group-007393-4caf029903d1`
Grouped report: `Docs/researches/groups/group-007393-4caf029903d1_research.md`

## `sources/mold/third-party/rust-demangle/test-harness/tests/top_level.rs`
Purpose: higher-level regression suite, also copied from upstream, covering many of the same legacy behaviors plus explicit unsupported-limit cases.

Important symbols/configuration: includes ignored tests for recursion/output limits and a `#[should_panic]` test for size limiting that the C port does not yet implement.

Dependencies/integration: uses harness macros `assert_contains` and `assert_ends_with` in addition to normal demangle helpers.

Risks/study notes: this file documents current feature gaps of the C port very clearly; ignored/panicking tests are a map of missing hardening rather than ordinary failures.
