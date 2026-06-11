# Research: sources/perfetto/protos/perfetto/metrics/android/android_blocking_calls_unagg.proto

Source group: `group-007473-5d893d56424b`
Grouped report: `Docs/researches/groups/group-007473-5d893d56424b_research.md`

## `sources/perfetto/protos/perfetto/metrics/android/android_blocking_calls_unagg.proto`
Unaggregated blocking-call output keyed by process metadata and repeated `AndroidBlockingCall` records. It imports the shared blocking-call and process metadata schemas. This is a broader trace summary than the CUJ-focused variants; risk is output size and ambiguity when multiple process instances share names.
