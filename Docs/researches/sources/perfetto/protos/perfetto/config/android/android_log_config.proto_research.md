# Research: sources/perfetto/protos/perfetto/config/android/android_log_config.proto

Source group: `group-007470-0be6f03702f3`
Grouped report: `Docs/researches/groups/group-007470-0be6f03702f3_research.md`

## `sources/perfetto/protos/perfetto/config/android/android_log_config.proto`
- Purpose: config schema for Android logcat collection.
- Important symbols: repeated `log_ids`, `min_prio`, `filter_tags`, `preserve_log_buffer`; field `2` is reserved.
- Dependencies: imports `android_log_constants.proto`.
- Integration role: controls which log buffers/tags/priorities enter a trace.
- Risks: preserving the preexisting log buffer changes trace scope materially and may increase sensitive-data exposure.
