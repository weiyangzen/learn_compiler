# Research: sources/lttng-tools/include/lttng/notification/notification-internal.hpp

Source group: `group-007312-6699c63e4480`
Grouped report: `Docs/researches/groups/group-007312-6699c63e4480_research.md`

## `sources/lttng-tools/include/lttng/notification/notification-internal.hpp`
Internal notification object and payload format. The real `lttng_notification` owns a trigger and its evaluation; `lttng_notification_comm` prefixes a variable-length serialized trigger/evaluation payload, and helpers create, serialize, deserialize, and expose const trigger/condition/evaluation views. It integrates directly with notification-channel reception and trigger/evaluation serialization code. Risk centers on maintaining serialized format compatibility across client/sessiond versions.
