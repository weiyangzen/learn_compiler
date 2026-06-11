# Research: sources/lttng-tools/include/lttng/action/snapshot-session.h

Source group: `group-007310-efafde595b0d`
Grouped report: `Docs/researches/groups/group-007310-efafde595b0d_research.md`

## `sources/lttng-tools/include/lttng/action/snapshot-session.h`
Public API for “take recording session snapshot” actions, including target session name, optional moved-in `lttng_snapshot_output`, and rate policy management. This subtype is richer than rotate/start/stop because it carries both session identity and output configuration. Risks are ownership transfer of `output` and the initially invalid state until required properties are set.
