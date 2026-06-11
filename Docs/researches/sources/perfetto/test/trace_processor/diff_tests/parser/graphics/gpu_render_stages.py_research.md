# Research: sources/perfetto/test/trace_processor/diff_tests/parser/graphics/gpu_render_stages.py

Source group: `group-007564-d1913545e32a`
Grouped report: `Docs/researches/groups/group-007564-d1913545e32a_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/parser/graphics/gpu_render_stages.py`
Purpose: synthetic GPU render-stage fixture covering stage/hardware-queue specs, late-arriving specs, missing specs, extra-data args, Vulkan debug marker naming, invalid queue/stage IDs, and subpass mask decoding. Important symbols are `add_gpu_render_stages_stage_spec`, `add_gpu_render_stages_hw_queue_spec`, `add_vk_debug_marker`, and Vulkan object-type constants used to scope debug names correctly. Integration role: exercises both track naming and per-slice argument enrichment. Risk/study note: many assertions depend on spec packets arriving after early slices, so the parser is expected to retroactively or lazily resolve names.
