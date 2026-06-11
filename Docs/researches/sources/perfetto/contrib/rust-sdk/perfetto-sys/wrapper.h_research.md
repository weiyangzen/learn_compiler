# Research: sources/perfetto/contrib/rust-sdk/perfetto-sys/wrapper.h

Source group: `group-007458-22605e44c83b`
Grouped report: `Docs/researches/groups/group-007458-22605e44c83b_research.md`

## `sources/perfetto/contrib/rust-sdk/perfetto-sys/wrapper.h`
Single bindgen entry header that includes the selected public ABI headers. Its role is to give bindgen a stable umbrella header instead of many separate parse roots. Risk is mostly omission: newly added ABI headers must be listed here to appear in generated Rust bindings.
