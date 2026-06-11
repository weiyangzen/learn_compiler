# Research: sources/perfetto/test/trace_processor/diff_tests/stdlib/android/android_slice_standardization.py

Source group: `group-007566-8d2a3bddde76`
Grouped report: `Docs/researches/groups/group-007566-8d2a3bddde76_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/stdlib/android/android_slice_standardization.py`
- Purpose: synthetic trace generator feeding Android slice-standardization stdlib tests.
- Important symbols: SystemUI package/process setup, long `slices_to_standardize` list, paired `add_atrace_async_begin/end` per raw slice name.
- Dependencies/integration: produces a high-variety corpus of Android slice names with numbers, hashes, paths, hex values, handler signatures, and log-like text.
- Risks/study notes: generator is essentially a fuzz corpus for normalization logic; the visible file does not test output itself.
