# Research: sources/perfetto/protos/perfetto/config/linux/journald_config.proto

Source group: `group-007471-1e0210acf307`
Grouped report: `Docs/researches/groups/group-007471-1e0210acf307_research.md`

## `sources/perfetto/protos/perfetto/config/linux/journald_config.proto`
Defines `SystemdJournaldConfig` for `linux.systemd_journald`. Important fields are `min_prio`, `filter_identifiers`, and `filter_units`, giving severity and source-unit filters over journal entries. Integration role is Linux journald log collection with simple server-side filtering semantics. Risks are filter mismatch and a subtle comment/schema mismatch: `min_prio` says “minimum priority” but also says unset `0` captures all priorities equivalently to `7`, so consumers must rely on producer interpretation rather than field name alone.
