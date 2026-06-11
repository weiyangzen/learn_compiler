# Research: sources/perfetto/src/traced/probes/ftrace/ftrace_config_utils.h

Source group: `group-007549-e130f45e1187`
Grouped report: `Docs/researches/groups/group-007549-e130f45e1187_research.md`

## `sources/perfetto/src/traced/probes/ftrace/ftrace_config_utils.h`
Declares the config utility surface and aliases `FtraceConfig` to the generated proto type. It also defines `FtraceConfigId` as a nonzero `uint64_t`, which is central to controller/muxer bookkeeping. Integration-wise, this header is shared by the controller, data source, and muxer layers as the light common contract for config validation and identity. Study note: the nonzero-ID convention is relied on throughout; zero means invalid/uninitialized.
