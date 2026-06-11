# Research: sources/perfetto/src/trace_processor/importers/proto/gpu_event_parser.cc

Source group: `group-007513-ae564947eb25`
Grouped report: `Docs/researches/groups/group-007513-ae564947eb25_research.md`

## `sources/perfetto/src/trace_processor/importers/proto/gpu_event_parser.cc`
Large parser for GPU counters, render-stage slices, Vulkan memory/API events, GPU logs, and total GPU memory counters. Key subsystems are counter track/group creation (`InternGpuCounterTrack`, `InsertCounterGroups`, `PushGpuCounterValue` with forwards/backwards-looking semantics), render-stage track/slice construction from interned or inline specs, Vulkan memory table insertion plus derived counters, debug-name tracking from Vulkan API events, and GPU log/memory-total handling. Dependencies are extensive: sequence-state interned lookup, process/gpu/track/slice/event trackers, `VulkanMemoryTracker`, storage tables, and many pbzero schemas. Risks: heavy reliance on interned descriptors and manual state caches; multiple legacy/new code paths coexist for counters; placeholder GPU queue names may be patched later; and several behaviors silently skip malformed/incomplete data while only incrementing stats/logs.
