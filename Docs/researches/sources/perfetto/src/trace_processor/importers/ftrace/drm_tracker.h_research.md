# Research: sources/perfetto/src/trace_processor/importers/ftrace/drm_tracker.h

Source group: `group-007506-47b39bdd4529`
Grouped report: `Docs/researches/groups/group-007506-47b39bdd4529_research.md`

## `sources/perfetto/src/trace_processor/importers/ftrace/drm_tracker.h`
- Purpose: declaration of DRM tracker structure, especially the job/fence identity model and retained queues/maps.
- Important symbols:
  - `ParseDrm(...)`: single importer entrypoint for all DRM-related ftrace field IDs.
  - `SchedJob`: compact multi-format job identifier abstraction.
    - Factory constructors: `WithFenceId`, `WithGlobalAndLocalId`, `WithGlobalId`, `WithLocalId`.
    - Equality prefers fence ID, then global ID, then local ID.
    - `GlobalHash` / `LocalHash` mirror that split for map keys.
  - `SchedRing`: per-ring execution state with `track_id`, `running_jobs`, and queued job slice map `out_slice_ids`.
  - `FenceTimeline`: per-fence-context state with `track_id`, `has_dma_fence_emit`, and `pending_fences`.
- Dependencies:
  - `FlatHashMap`, `MurmurHash`, `StringView`, `protozero::ConstBytes`, `ArgsTracker`, `TraceStorage`, STL deque/memory.
- Integration role: defines long-lived importer state for correlating decoded ftrace events across time and across thread-vs-custom-track views.
- Risks:
  - `FenceTimeline::has_dma_fence_emit` is declared without an in-class initializer; safe behavior depends on its initialization in object construction elsewhere, which is not visible here.
  - `SchedJob::operator==` assumes local-ID comparison means “same ring”; misuse across rings would be ambiguous.
  - `sched_rings_` keys are `base::StringView`; lifetime safety depends on the underlying name storage remaining valid.
- Study notes:
  - The type design is strongly shaped by kernel ABI evolution, and comments document that split clearly.
  - Separate `GlobalHash` and `LocalHash` are critical because the same logical job is looked up through different ID forms at queue/run/done stages.
