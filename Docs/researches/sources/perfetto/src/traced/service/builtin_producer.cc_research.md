# Research: sources/perfetto/src/traced/service/builtin_producer.cc

Source group: `group-007552-f98d4561f41d`
Grouped report: `Docs/researches/groups/group-007552-f98d4561f41d_research.md`

## `sources/perfetto/src/traced/service/builtin_producer.cc`
- Purpose: implements built-in data sources hosted directly inside `traced`, mainly metatrace plus Android sysprop-driven control of lazy daemons and SDK/sysprop guard state.
- Important symbols: datasource/property name constants; `BuiltinProducer::ConnectInProcess`, `OnConnect`, `SetupDataSource`, `StartDataSource`, `StopDataSource`, `MaybeInitiateLazyStop`, `Flush`, `SetAndroidProperty`.
- Dependencies: `TracingService` producer endpoint, `MetatraceWriter`, `TaskRunner`, Android system properties on Android builds, `AndroidSdkSyspropGuardConfig` decoder.
- Integration role: internal producer registered directly with traced service, avoiding IPC for metatrace and acting as a control plane for starting/stopping helper daemons via properties.
- Risks: many behaviors are Android/in-tree only and guarded by build flags; property writes are stateful and partially irreversible (`android_sdk_sysprop_guard_state_` comments say initialized state cannot be undone); delayed stop logic depends on generation counters to avoid property flapping.
- Study notes: `SetupDataSource` handles most lazy/sysprop sources, while `StartDataSource` is effectively only for metatrace writer creation. `StopDataSource` acks metatrace synchronously but not lazy sources.
