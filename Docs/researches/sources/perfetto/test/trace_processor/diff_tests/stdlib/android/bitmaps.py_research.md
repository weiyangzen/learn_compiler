# Research: sources/perfetto/test/trace_processor/diff_tests/stdlib/android/bitmaps.py

Source group: `group-007566-8d2a3bddde76`
Grouped report: `Docs/researches/groups/group-007566-8d2a3bddde76_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/stdlib/android/bitmaps.py`
- Purpose: stdlib tests for bitmap memory/count interval tables derived from a real SystemUI benchmark trace.
- Important symbols: `AndroidBitmaps(TestSuite)`, module `android.bitmaps`, tables `android_bitmap_counters_per_process`, `android_bitmap_count`, `android_bitmap_memory`.
- Dependencies/integration: joins derived counters back to `process`; validates intervalized bitmap state rather than raw heap objects.
- Risks/study notes: outputs include very large durations and values, so interval stitching and monotonic counter interpretation are core behaviors.
