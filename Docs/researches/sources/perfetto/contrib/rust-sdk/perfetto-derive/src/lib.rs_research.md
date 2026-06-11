# Research: sources/perfetto/contrib/rust-sdk/perfetto-derive/src/lib.rs

Source group: `group-007458-22605e44c83b`
Grouped report: `Docs/researches/groups/group-007458-22605e44c83b_research.md`

## `sources/perfetto/contrib/rust-sdk/perfetto-derive/src/lib.rs`
Implements the `#[tracefn]` proc macro. `MacroArgs::from_exprs` parses one string category plus optional `prefix = "..."`
and `flush = bool`; `tracefn` then wraps an `ItemFn` to emit `SliceBegin`/`SliceEnd` track events and record arguments as debug strings using `format!("{:?}", arg)`. Important risks: only typed function arguments are handled, argument types must implement `Debug`, and panics inside the wrapped body skip the generated `SliceEnd` because the end event is emitted after body execution.
