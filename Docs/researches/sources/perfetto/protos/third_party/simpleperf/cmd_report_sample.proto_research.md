# Research: sources/perfetto/protos/third_party/simpleperf/cmd_report_sample.proto

Source group: `group-007479-e00ce31cbe88`
Grouped report: `Docs/researches/groups/group-007479-e00ce31cbe88_research.md`

## `sources/perfetto/protos/third_party/simpleperf/cmd_report_sample.proto`
Purpose: proto2 schema for the `cmd_report_sample` file format emitted by simpleperf, including the framing rules in the header comment.

Important symbols/configuration: root `Record` uses `oneof record_data` over `Sample`, `LostSituation`, `File`, `Thread`, `MetaInfo`, and `ContextSwitch`. `Sample` carries `callchain`, event counters, and optional `UnwindingResult`. `File` holds symbol and mangled-symbol tables keyed by `id`. `option optimize_for = LITE_RUNTIME` keeps generated code smaller.

Dependencies/integration: package is `perfetto.third_party.simpleperf.proto`; this schema is used by test infrastructure to synthesize or decode simpleperf records and by descriptor-based dynamic proto creation.

Risks/study notes: the actual file format is not plain proto stream; it is magic/version + length-delimited `Record` messages terminated by size `0`. `symbol_id` can be `-1`, so consumers must not assume unsigned indexing. `event_type_id` depends on `MetaInfo.event_type` ordering.
