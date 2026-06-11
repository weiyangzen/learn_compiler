# Research: sources/perfetto/contrib/rust-sdk/perfetto/src/track_event.rs

Source group: `group-007460-516e89ee64dd`
Grouped report: `Docs/researches/groups/group-007460-516e89ee64dd_research.md`

## `sources/perfetto/contrib/rust-sdk/perfetto/src/track_event.rs`
Rust-side track event API over `perfetto_sdk_sys`, covering lifecycle (`TrackEvent::init/publish_categories`), category registration/callbacks (`TrackEventCategory`), emission (`EventContext`, `TrackEventType`, `track_event!*` macros), low-level packet access (`TraceContext`), and descriptor-backed tracks/flows/proto extras. It depends on crate-local protobuf writers/decoders, heap buffers, interned-data enums, and many FFI structs; integration is via generated `perfetto_te_ns` modules from `track_event_categories!` and tests that decode produced trace packets. Main risks are FFI lifetime/aliasing correctness around `CString`/buffer-backed extras, `static mut CATEGORIES` guarded only by mutex discipline, panic-abort behavior in callbacks, and `unwrap()` on C string creation; study the tests because they show the intended ABI contract and wire-format effects.
