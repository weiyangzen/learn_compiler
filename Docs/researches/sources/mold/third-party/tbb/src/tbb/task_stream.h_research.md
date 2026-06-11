# Research: sources/mold/third-party/tbb/src/tbb/task_stream.h

Source group: `group-007407-26a2771110fc`
Grouped report: `Docs/researches/groups/group-007407-26a2771110fc_research.md`

## `sources/mold/third-party/tbb/src/tbb/task_stream.h`
- Purpose: striped queue container for fairness-oriented task streams (resume/fifo/possibly critical) with lane-based push/pop and isolation-aware extraction.
- Important symbols/config: `queue_and_mutex`, population bitmap helpers, lane selectors (`random_lane_selector`, `subsequent_lane_selector`, `preceding_lane_selector`), accessor specializations (`front_accessor`, `back_nonnull_accessor`), and `task_stream` methods `initialize/push/pop/pop_specific/empty`.
- Dependencies/integration/risk: depends on `cache_aligned_allocator`, `mutex`, `scheduler_common.h`, and `FastRandom`. Integration role is arena-global task-stream storage. Risks: lane count is capped by bitmap width and rounded to a power of two; `pop_specific` and `look_specific` can degrade to linear scans and may leave `nullptr` tombstones in queues for isolation filtering.
