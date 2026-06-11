# Research: sources/perfetto/src/trace_processor/importers/proto/gpu_event_parser.h

Source group: `group-007513-ae564947eb25`
Grouped report: `Docs/researches/groups/group-007513-ae564947eb25_research.md`

## `sources/perfetto/src/trace_processor/importers/proto/gpu_event_parser.h`
Declares the multi-domain GPU parser and its internal caches. Important state includes legacy inline-counter `gpu_counter_state_`, interned-path `gpu_counter_last_id_`, render-stage queue/stage metadata, graphics-context insertion cache, Vulkan memory accumulation maps, and debug marker maps. Integration role is the main backend for `GraphicsEventModule`. Study note: public interface covers several packet families, showing this class is a broad aggregation point rather than a narrowly scoped parser.
