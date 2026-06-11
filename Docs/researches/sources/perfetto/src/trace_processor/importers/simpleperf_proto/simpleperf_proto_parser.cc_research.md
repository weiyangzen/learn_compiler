# Research: sources/perfetto/src/trace_processor/importers/simpleperf_proto/simpleperf_proto_parser.cc

Source group: `group-007517-f3a9fee2ed60`
Grouped report: `Docs/researches/groups/group-007517-f3a9fee2ed60_research.md`

## `sources/perfetto/src/trace_processor/importers/simpleperf_proto/simpleperf_proto_parser.cc`
Purpose: parser sink for timestamped simpleperf records emitted by the tokenizer. It currently handles samples, thread metadata, and leaves context-switch support as TODO.

Important symbols/configuration: sample parsing reverses simpleperf’s leaf-to-root callchain into Perfetto’s root-to-leaf depth convention, resolves `file_id` to a `DummyMemoryMapping`, optionally resolves symbol names from the tracker, interns frames/callsites via stack-profile infrastructure, and inserts `cpu_profile_stack_sample` rows. Thread records update thread/process identity and names. Risks/study notes: missing file mappings drop the whole sample with `stats::simpleperf_missing_file_mapping`; context-switch records are recognized but ignored, so scheduler coverage is incomplete.
