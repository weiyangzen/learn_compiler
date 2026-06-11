# Research: sources/perfetto/src/traced/probes/power/android_power_data_source.h

Source group: `group-007551-20b46b6eb29b`
Grouped report: `Docs/researches/groups/group-007551-20b46b6eb29b_research.md`

## `sources/perfetto/src/traced/probes/power/android_power_data_source.h`
Declares `AndroidPowerDataSource`, a `ProbesDataSource` subclass with polling, incremental-state clearing, and dynamic-library indirection. Important state: `counters_enabled_`, feature toggles for rails/energy/entity residency, `poll_interval_ms_`, `should_emit_descriptors_`, `session_uuid_`, `writer_`, `lib_`, and `weak_factory_`. Integration role is the producer-facing interface used by `ProbesProducer`; study note: `GetWeakPtr() const` is declared here but not implemented in the visible `.cc`, suggesting it may be unused or implemented elsewhere in omitted code.
