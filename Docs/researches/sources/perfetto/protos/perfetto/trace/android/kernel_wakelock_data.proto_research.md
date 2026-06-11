# Research: sources/perfetto/protos/perfetto/trace/android/kernel_wakelock_data.proto

Source group: `group-007475-8ebe6f55a90a`
Grouped report: `Docs/researches/groups/group-007475-8ebe6f55a90a_research.md`

## `sources/perfetto/protos/perfetto/trace/android/kernel_wakelock_data.proto`
Purpose: compact kernel/native wakelock accounting with interning. Key symbols: `KernelWakelockData.Wakelock`, type enum, repeated newly interned definitions plus packed `wakelock_id`/`time_held_millis`, and `error_flags`. Dependencies: self-contained. Integration role: periodic wakelock usage reporting complementary to app wakelock events. Risks/study: `time_held_millis` semantics change depending on whether the wakelock was interned in the same packet; consumers must join by positional index.
