# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/pixel/camera.sql

Source group: `group-007527-68bba506c1d0`
Grouped report: `Docs/researches/groups/group-007527-68bba506c1d0_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/pixel/camera.sql`
- Purpose: Pixel camera-specific analysis tables. Key symbols: `pixel_camera_frames` parses `thread_slice.name` into `node`/`port_group`/`frame_number`/`cam_id`; `_rss_gca`, `_rss_camera_hal`, `_rss_cameraserver`, `_dma_span`, and `pixel_camera_memory_span` build memory/DMA timelines via `SPAN_OUTER_JOIN`. Deps: `counters.global_tracks`, `linux.memory.process`, `slices.with_context`, `thread_slice`, process/memory tables, counter tables. Integration: reusable stdlib layer for camera performance studies. Risks/study notes: frame parsing hardcodes `cam*_*:* (frame *)`; process selection uses `GLOB` + `LIMIT 1`, so naming drift or multiple matching processes can misattribute RSS.
