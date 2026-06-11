# Research: sources/perfetto/protos/perfetto/trace/android/app_wakelock_data.proto

Source group: `group-007475-8ebe6f55a90a`
Grouped report: `Docs/researches/groups/group-007475-8ebe6f55a90a_research.md`

## `sources/perfetto/protos/perfetto/trace/android/app_wakelock_data.proto`
Purpose: compact wakelock event encoding with interning. Key symbols: `AppWakelockInfo` and `AppWakelockBundle` with parallel `intern_id` and `encoded_ts` arrays. Dependencies: self-contained. Integration role: reduces trace size for frequent wakelock acquire/release activity. Risks/study: bundle decoding depends on paired-array positional alignment and bit-packed timestamp/event encoding; single-packet shortcut fields (`info`, `acquired`) are special cases.
