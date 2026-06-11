# Research: sources/perfetto/src/android_internal/health_hal.cc

Source group: `group-007482-2f4ef81cd275`
Grouped report: `Docs/researches/groups/group-007482-2f4ef81cd275_research.md`

## `sources/perfetto/src/android_internal/health_hal.cc`
Implements battery counter reads across both AIDL and legacy HIDL health services. `HealthService g_svc`, `ResetService`, `GetBatteryCounterAidl`, and `GetBatteryCounterHidl` choose the service at runtime and normalize outputs like voltage to microvolts. It clears cached service handles on dead-object errors. Risk: singleton state is unsynchronized, and HIDL callback/result handling depends on blocking-inline callback semantics documented elsewhere.
