# Research: sources/perfetto/test/trace_processor/diff_tests/parser/graphics/tests_gpu_trace.py

Source group: `group-007565-22c47b6d85b7`
Grouped report: `Docs/researches/groups/group-007565-22c47b6d85b7_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/parser/graphics/tests_gpu_trace.py`
GPU parser diff-test suite covering counters, GPU metadata, render stages, Vulkan API slices, logs, compute kernels, flows, and machine-id handling. Key symbols are `GraphicsGpuTrace(TestSuite)` and many `DiffTestBlueprint`s using `Path`, `DataPath`, `TextProto`, `TraceInjector`, and SQL over `gpu`, `gpu_track`, `gpu_slice`, `gpu_counter_track`, `counter`, `args`, and `flow`. It integrates as the high-level regression surface for multiple graphics import paths, including legacy inline descriptors vs interned descriptors and stdlib modules such as `std.gpu.context`. Main risks are subtle semantic lock-in to current parser behavior, including odd legacy outcomes (`duplicate_ids_different_sequences` shows cross-sequence corruption-like behavior), reliance on argument-key filtering, and forward-looking counter zero-fill semantics. Study notes: this file is the map of expected graphics schema shape and corner cases; the paired synthetic traces/textprotos are the implementation clues.
