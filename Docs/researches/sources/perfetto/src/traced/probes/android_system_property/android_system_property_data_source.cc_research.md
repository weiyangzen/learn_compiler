# Research: sources/perfetto/src/traced/probes/android_system_property/android_system_property_data_source.cc

Source group: `group-007546-cfafac1dc6e8`
Grouped report: `Docs/researches/groups/group-007546-cfafac1dc6e8_research.md`

## `sources/perfetto/src/traced/probes/android_system_property/android_system_property_data_source.cc`
Implements the `android.system_property` probe data source: it decodes `AndroidSystemPropertyConfig`, clamps `poll_ms` to a 100 ms minimum, filters configured property names to the hardcoded `debug.tracing.` prefix, and writes `android_system_property` packets through a `TraceWriter`. Key flow is `Start() -> Tick() -> WriteState()`, with polling aligned to wall-clock modulo the poll period and timestamps taken from boot time; on Android, `ReadProperty()` delegates to `base::GetAndroidProp`, otherwise it logs unsupported-platform errors. Integration risk is predictable-but-chatty flushing: every write forces `writer_->Flush()` to avoid DISCARD-buffer loss for slow emitters, so this source trades throughput for delivery reliability.
