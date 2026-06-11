# Research: sources/mold/third-party/tbb/src/tbb/parallel_pipeline.cpp

Source group: `group-007406-4a70ca9b1164`
Grouped report: `Docs/researches/groups/group-007406-4a70ca9b1164_research.md`

## `sources/mold/third-party/tbb/src/tbb/parallel_pipeline.cpp`
- Purpose: implementation of `parallel_pipeline`, including token tracking, filter chaining, ordered/serial buffering, and stage task recycling.
- Important symbols: `pipeline`, `input_buffer`, `task_info`, `stage_task`, exported `parallel_pipeline`, `set_end_of_input`.
- Dependencies: public `parallel_pipeline.h`, `spin_mutex`, allocators, `itt_notify.h`, TLS, `_exception.h`, small-object allocator.
- Integration role: executes filter trees as linearized runtime pipelines with bounded in-flight tokens and serialized stages where required.
- Behavior: first filter spawns or recycles `stage_task`s; serial filters use `input_buffer` to delay out-of-order tokens; parallel nullable-input filters use TLS to mark per-thread end-of-input.
- Risks: ownership is subtle because `stage_task` inherits `task_info` and may recycle itself; `input_buffer` grows dynamically and relies on token arithmetic modulo power-of-two array size; nullable-object semantics are easy to misread.
