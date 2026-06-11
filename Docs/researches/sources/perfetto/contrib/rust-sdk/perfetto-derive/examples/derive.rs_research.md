# Research: sources/perfetto/contrib/rust-sdk/perfetto-derive/examples/derive.rs

Source group: `group-007458-22605e44c83b`
Grouped report: `Docs/researches/groups/group-007458-22605e44c83b_research.md`

## `sources/perfetto/contrib/rust-sdk/perfetto-derive/examples/derive.rs`
Example binary showing the `#[tracefn]` attribute in a realistic loop. It registers track-event categories, initializes the system backend, and instruments two functions, including one with `flush = true`. Risks visible in the example are intentional infinite looping and `unwrap()`/`assert_eq!` panics, which would also stress macro-generated begin/end event symmetry.
