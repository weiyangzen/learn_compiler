# Research: sources/perfetto/src/tools/ftrace_proto_gen/main.cc

Source group: `group-007496-f16eb8dd96e7`
Grouped report: `Docs/researches/groups/group-007496-f16eb8dd96e7_research.md`

## `sources/perfetto/src/tools/ftrace_proto_gen/main.cc`
Purpose: top-level generator executable that loads the allowlist and descriptor set, scans input `format` files, and writes generated proto/schema-support outputs. Important symbols are CLI parsing for `-w/-o/-d/-b/-c`, `MakeOFStream/MakeVerifyStream`, and the main loops over event groups and input dirs; integration role is the production driver for emitting `ftrace_event.proto`, per-group protos, `ftrace_descriptors.cc`, `event_info.cc`, and optional `all_protos.gni`; risks/study notes: missing format files are silently skipped, `new_events` is collected but unused here, and output paths for descriptor/event-info files are hard-coded.
