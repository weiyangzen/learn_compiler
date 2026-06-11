# Research: sources/perfetto/protos/third_party/simpleperf/record_file.proto

Source group: `group-007479-e00ce31cbe88`
Grouped report: `Docs/researches/groups/group-007479-e00ce31cbe88_research.md`

## `sources/perfetto/protos/third_party/simpleperf/record_file.proto`
Purpose: proto3 schema for message types embedded in simpleperf `perf.data`-related features.

Important symbols/configuration: `DebugUnwindFeature` lists external files; `FileFeature` models DSOs with enum `DsoType`, symbol table, and `oneof type_specific_msg` for dex/elf/kernel-module details.

Dependencies/integration: complements `cmd_report_sample.proto`; Python tooling can dynamically decode these messages from descriptor sets when inspecting simpleperf-related binary data.

Risks/study notes: comments document intentional schema drift from upstream simpleperf, notably replacing a raw integer `type` with enum `DsoType` while relying on wire-format compatibility between enum/int32 and original uint32 storage.
