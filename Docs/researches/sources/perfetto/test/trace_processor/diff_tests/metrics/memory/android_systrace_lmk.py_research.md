# Research: sources/perfetto/test/trace_processor/diff_tests/metrics/memory/android_systrace_lmk.py

Source group: `group-007563-4c3f8b92ff88`
Grouped report: `Docs/researches/groups/group-007563-4c3f8b92ff88_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/metrics/memory/android_systrace_lmk.py`
Purpose: synthetic low-memory-killer trace combining OOM score metadata and systrace LMK slice. Important symbols: `add_oom_score_update` for victim PID 3 and atrace slice `lmk,3,1,900`. Dependencies/integration: feeds `android_lmk`. Risks/study notes: string format in the atrace buffer is a parser contract; the output is expected to bucket by the score from the LMK event, not the earlier process OOM score.
