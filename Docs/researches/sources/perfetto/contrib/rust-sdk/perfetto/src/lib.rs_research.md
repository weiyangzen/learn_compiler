# Research: sources/perfetto/contrib/rust-sdk/perfetto/src/lib.rs

Source group: `group-007459-887acb8ea829`
Grouped report: `Docs/researches/groups/group-007459-887acb8ea829_research.md`

## `sources/perfetto/contrib/rust-sdk/perfetto/src/lib.rs`
The crate root exposes the SDK modules, defines `fnv1a`, branch-hint macros `__likely!`/`__unlikely!`, and the internal `__box_as_mut_ptr` helper. Test-only code also establishes a singleton Perfetto producer environment and a `TracingSessionBuilder` that emits minimal `TraceConfig` protobufs for data source and track-event tests. Integration-wise this file is the crate surface and test harness entry; the main risks are the unstable `intrinsics` feature gate, reliance on raw box-to-pointer conversion, and the fact that test infrastructure assumes Perfetto global state can only be initialized once.
