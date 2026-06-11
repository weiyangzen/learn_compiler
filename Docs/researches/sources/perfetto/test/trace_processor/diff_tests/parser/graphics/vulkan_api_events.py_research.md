# Research: sources/perfetto/test/trace_processor/diff_tests/parser/graphics/vulkan_api_events.py

Source group: `group-007565-22c47b6d85b7`
Grouped report: `Docs/researches/groups/group-007565-22c47b6d85b7_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/parser/graphics/vulkan_api_events.py`
Synthetic trace generator for Vulkan queue submit events. It depends on `synth_common.create_trace()` and emits two `add_vk_queue_submit` calls with different command-buffer arities, then serializes protobuf bytes to stdout. Its integration role is feeding `test_vulkan_api_events` in the graphics suite to verify `gpu_track/gpu_slice` materialization and argument extraction (`command_buffers[n]`, `pid`, `tid`, `submission_id`). Risk is minimal logic here; correctness mostly depends on `synth_common` encoding matching parser expectations. Study note: the second event is intentionally multi-buffer to exercise indexed arg extraction.
