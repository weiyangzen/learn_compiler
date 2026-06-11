# Research: sources/lttng-tools/include/lttng/notification/notification.h

Source group: `group-007312-6699c63e4480`
Grouped report: `Docs/researches/groups/group-007312-6699c63e4480_research.md`

## `sources/lttng-tools/include/lttng/notification/notification.h`
Public opaque API for inspecting received notifications. It exposes getters for the firing condition, evaluation, and originating trigger, all returning borrowed pointers owned by the notification object, plus a destroy call. Integration role is deliberately read-only and mirrors the internal object model without exposing serialization or ownership internals. Risk is lifetime misuse after destroying the notification.
