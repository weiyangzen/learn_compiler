# Research: sources/perfetto/src/traced/probes/android_system_property/android_system_property_data_source.h

Source group: `group-007546-cfafac1dc6e8`
Grouped report: `Docs/researches/groups/group-007546-cfafac1dc6e8_research.md`

## `sources/perfetto/src/traced/probes/android_system_property/android_system_property_data_source.h`
Declares a `ProbesDataSource` subclass with explicit `Start`/`Flush` overrides and a virtual `ReadProperty()` seam for tests. Important state is `task_runner_`, `writer_`, `poll_period_ms_`, filtered `property_names_`, and a tail-positioned `WeakPtrFactory` used to safely reschedule `Tick()`. Study note: the API surface is intentionally small; almost all behavior is in constructor-time config validation plus periodic packet emission.
