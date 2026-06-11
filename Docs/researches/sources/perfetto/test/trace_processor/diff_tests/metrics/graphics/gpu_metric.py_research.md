# Research: sources/perfetto/test/trace_processor/diff_tests/metrics/graphics/gpu_metric.py

Source group: `group-007563-4c3f8b92ff88`
Grouped report: `Docs/researches/groups/group-007563-4c3f8b92ff88_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/metrics/graphics/gpu_metric.py`
Purpose: synthetic GPU memory-total trace across processes and global total. Important symbols: `add_gpu_mem_total_ftrace_event`, comments encoding expected max/min/avg calculations, and duplicate process name `app_2` for PID 2 and 3 to test name aggregation. Dependencies/integration: feeds `android_gpu` metric. Risks/study notes: averages are duration-weighted between samples, not arithmetic means; name-based aggregation is explicit in the comments and output expectations.
