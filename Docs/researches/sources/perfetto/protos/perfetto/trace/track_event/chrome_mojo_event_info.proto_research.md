# Research: sources/perfetto/protos/perfetto/trace/track_event/chrome_mojo_event_info.proto

Source group: `group-007477-011ef96044b2`
Grouped report: `Docs/researches/groups/group-007477-011ef96044b2_research.md`

## `sources/perfetto/protos/perfetto/trace/track_event/chrome_mojo_event_info.proto`
Purpose: identifies Mojo message handling and watcher notifications. Important symbols: interface tags, `ipc_hash`, `mojo_interface_method_iid`, reply flag, payload sizes. Integration role: optional `TrackEvent.chrome_mojo_event_info`. Risks/study: method identity may be unsymbolized and resolved offline; there are multiple size notions (`payload_size`, `data_num_bytes`).
