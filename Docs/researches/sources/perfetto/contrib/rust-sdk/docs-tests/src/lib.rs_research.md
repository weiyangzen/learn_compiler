# Research: sources/perfetto/contrib/rust-sdk/docs-tests/src/lib.rs

Source group: `group-007458-22605e44c83b`
Grouped report: `Docs/researches/groups/group-007458-22605e44c83b_research.md`

## `sources/perfetto/contrib/rust-sdk/docs-tests/src/lib.rs`
Single-purpose crate body that turns a markdown document into crate-level docs via `include_str!`. Its only job is to make Rust doc code blocks in `docs/getting-started/rust-sdk.md` compile during workspace builds. Risk is path fragility: moving the doc file breaks this compile test immediately.
