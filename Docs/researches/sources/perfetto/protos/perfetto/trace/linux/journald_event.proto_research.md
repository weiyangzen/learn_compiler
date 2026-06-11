# Research: sources/perfetto/protos/perfetto/trace/linux/journald_event.proto

Source group: `group-007476-df244e3ff851`
Grouped report: `Docs/researches/groups/group-007476-df244e3ff851_research.md`

## `sources/perfetto/protos/perfetto/trace/linux/journald_event.proto`
Schema for systemd-journald log entries emitted by traced_probes’ `linux.systemd_journald` data source. `SystemdJournaldEvent` captures trusted process metadata (`pid/tid/uid/gid/comm/exe/systemd_unit/hostname/transport`), app-provided fields (`tag/message`), priority, and flush-time stats (`num_total`, `num_failed`). Risk/study: trusted vs untrusted provenance is explicitly documented and should guide UI/analysis trust decisions.
