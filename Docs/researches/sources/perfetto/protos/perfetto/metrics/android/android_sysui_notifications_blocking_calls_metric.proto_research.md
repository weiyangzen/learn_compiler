# Research: sources/perfetto/protos/perfetto/metrics/android/android_sysui_notifications_blocking_calls_metric.proto

Source group: `group-007473-5d893d56424b`
Grouped report: `Docs/researches/groups/group-007473-5d893d56424b_research.md`

## `sources/perfetto/protos/perfetto/metrics/android/android_sysui_notifications_blocking_calls_metric.proto`
Very small wrapper around repeated `AndroidBlockingCall` for SystemUI notifications. It imports the shared blocking-call schema and adds no extra metadata. Integration role is narrow and explicit: consumer code must know the scope from the message type, because the payload itself does not restate it.
