# Research: sources/perfetto/src/perfetto_cmd/config_unittest.cc

Source group: `group-007488-f99ee87c6b49`
Grouped report: `Docs/researches/groups/group-007488-f99ee87c6b49_research.md`

## `sources/perfetto/src/perfetto_cmd/config_unittest.cc`
- Purpose: unit coverage for `CreateConfigFromOptions`.
- Important symbols/tests: validates time parsing across `ms/s/m/h`, size parsing across `kb/mb/gb`, empty/invalid inputs, default `write_into_file` behavior, and full-category expansion into serialized `FtraceConfig`.
- Dependencies/integration: parses the raw `ftrace_config_raw()` bytes back into generated proto objects, so tests cover both config composition and protobuf serialization format expectations.
- Risks/study notes: hypervisor handling is verified for both legacy `hyp` and newer `hypervisor` names; tests also assert ordering assumptions for data sources (`linux.ftrace` first, hypervisor instance second when both exist).
