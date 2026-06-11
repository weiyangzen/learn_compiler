# Research: sources/perfetto/test/trace_processor/diff_tests/metrics/memory/android_ion.py

Source group: `group-007563-4c3f8b92ff88`
Grouped report: `Docs/researches/groups/group-007563-4c3f8b92ff88_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/metrics/memory/android_ion.py`
Purpose: synthetic ION allocation/free trace. Important symbols: `add_ion_event` with `heap_name`, `len`, and optional `size`; heaps `system` and `adsp`. Dependencies/integration: consumed by `android_ion` metric. Risks/study notes: mixture of `len` and `size` fields is intentional and likely tests parser handling of alloc deltas vs current allocation totals.
