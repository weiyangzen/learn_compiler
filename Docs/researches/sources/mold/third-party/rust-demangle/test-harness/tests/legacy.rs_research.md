# Research: sources/mold/third-party/rust-demangle/test-harness/tests/legacy.rs

Source group: `group-007393-4caf029903d1`
Grouped report: `Docs/researches/groups/group-007393-4caf029903d1_research.md`

## `sources/mold/third-party/rust-demangle/test-harness/tests/legacy.rs`
Purpose: legacy Rust mangling conformance tests copied from upstream `rustc-demangle`, adapted to run through the C-vs-Rust wrapper.

Important symbols/configuration: helper macros `t`, `t_err`, `t_nohash`; tests cover basic symbols, dollar escapes, OS X/Windows prefixes, trait impls, hash stripping, thinlto suffixes, invalid inputs, UTF-8 identifiers, and specific regressions.

Dependencies/integration: uses `try_demangle`/`demangle` from the harness crate.

Risks/study notes: comments say `#[should_panic]` was added where needed, but none are visible in this file; any mismatch here indicates semantic drift in legacy decoding.
