# Research: sources/lttng-tools/src/common/notification.cpp

Source group: `group-007335-b064c5ad3fba`
Grouped report: `Docs/researches/groups/group-007335-b064c5ad3fba_research.md`

## `sources/lttng-tools/src/common/notification.cpp`
- Purpose: owns creation, serialization, deserialization, and accessor logic for `lttng_notification`, which couples a trigger with a condition evaluation.
- Important symbols: `lttng_notification_create()`, `lttng_notification_serialize()`, `lttng_notification_create_from_payload()`, `lttng_notification_destroy()`, and const/non-const getters for trigger/condition/evaluation.
- Dependencies: payload/payload-view utilities plus internal trigger/condition/evaluation serialization APIs.
- Integration role: forms the notification transport object exchanged between subsystems when trigger conditions are evaluated and reported.
- Risks/study notes: deserialization validates inner object sizes against the header length, so wire-format corruption is caught early; ownership is transferred into the notification object and explicitly released on error; the code assumes payload layout compatibility with `lttng_trigger_*` and `lttng_evaluation_*` serializers.
