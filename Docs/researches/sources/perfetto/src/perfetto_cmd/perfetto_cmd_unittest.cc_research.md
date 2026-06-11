# Research: sources/perfetto/src/perfetto_cmd/perfetto_cmd_unittest.cc

Source group: `group-007488-f99ee87c6b49`
Grouped report: `Docs/researches/groups/group-007488-f99ee87c6b49_research.md`

## `sources/perfetto/src/perfetto_cmd/perfetto_cmd_unittest.cc`
- Purpose: tests CLI parsing behaviors and Android trace-config extraction.
- Important symbols/tests: `ParseCmdline` helper exercises `--add-note` parsing, including empty values and values containing `=`. Android-only tests validate `ParseTraceConfigFromMmapedTrace` against invalid input, trusted/untrusted trace packets, and selecting only trusted embedded configs.
- Dependencies/integration: reaches into private `trace_config_` via friend access; reuses `PacketWriter` and generated trace protos to produce realistic trace files.
- Risks/study notes: tests document that notes without `=` are accepted with empty value, and that malicious earlier packets without `trusted_uid` must be ignored even if later trusted config exists.
