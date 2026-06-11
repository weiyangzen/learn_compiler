# Research: sources/perfetto/protos/perfetto/config/ftrace/frozen_ftrace_config.proto

Source group: `group-007471-1e0210acf307`
Grouped report: `Docs/researches/groups/group-007471-1e0210acf307_research.md`

## `sources/perfetto/protos/perfetto/config/ftrace/frozen_ftrace_config.proto`
Defines `FrozenFtraceConfig` with required-in-practice `instance_name` semantics documented in comments. Purpose is selecting the tracefs instance holding previous-boot ftrace data. Integration role is the config payload for `linux.frozen_ftrace`. Risk is operational: wrong or missing instance name makes the source unusable, and the schema does not enforce requiredness.
