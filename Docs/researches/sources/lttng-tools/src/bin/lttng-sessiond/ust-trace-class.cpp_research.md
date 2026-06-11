# Research: sources/lttng-tools/src/bin/lttng-sessiond/ust-trace-class.cpp

Source group: `group-007324-5c439e7a1508`
Grouped report: `Docs/researches/groups/group-007324-5c439e7a1508_research.md`

## `sources/lttng-tools/src/bin/lttng-sessiond/ust-trace-class.cpp`
- Purpose: implements the central UST trace-class: metadata accumulation/emission, channel and enum registries, packet-header schema, and lifecycle teardown.
- Important symbols/configuration: constructor initializes UUID, optional shm-backed metadata file, `_channels`, `_enums`, `_clock`, `_metadata_generating_visitor`, and packet header; `_create_packet_header()` defines magic/uuid/stream ids; `add_channel()` creates `ust::stream_class` with callbacks that serialize metadata on registration/event addition; `create_or_find_enum()` deduplicates enums structurally and assigns ids; `regenerate_metadata()` resets clock + metadata and re-runs visitor generation.
- Dependencies/integration: integrates filesystem helpers (`run_as_*`), RCU hash tables, notification thread channel removal, CTF/TSDL visitors, stream-class callbacks, and enum lookup used by field conversion.
- Risks: teardown sequencing is delicate: channels and enums are removed from LFHTs and freed via RCU; metadata buffer growth guards overflow but uses raw `realloc`/`memcpy`; `enumeration()` acquires an RCU read lock and returns a lock-carrying reference, so callers must respect that lifetime model.
- Study notes: metadata can be emitted both to consumerd and to a crash-recovery file under `--shm-path`; `_used_channel_id` versus `_next_channel_id` is a subtle two-counter scheme preventing overflow while keeping ids monotonic.
