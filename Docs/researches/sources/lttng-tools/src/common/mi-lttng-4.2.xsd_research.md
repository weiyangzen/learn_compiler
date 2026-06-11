# Research: sources/lttng-tools/src/common/mi-lttng-4.2.xsd

Source group: `group-007334-de36b144bfc1`
Grouped report: `Docs/researches/groups/group-007334-de36b144bfc1_research.md`

## `sources/lttng-tools/src/common/mi-lttng-4.2.xsd`
- Purpose: XML schema for the LTTng machine interface version `4.2`, defining allowed output structure, enums, ranges, and polymorphic subtypes for commands and entities.
- Important symbols/configuration: schema version `4.2`, namespace `https://lttng.org/xml/ns/lttng-mi`, typed definitions for events, channels, sessions, locations, kernel probe locations, userspace probe locations, log level rules, triggers/actions/conditions, rotation schedules, and data stream memory usage reporting.
- Dependencies/integration: the schema mirrors MI element names emitted by `mi-lttng.cpp` and serializers like `kernel-probe.cpp` / `log-level-rule.cpp`; it is effectively the external contract for XML consumers.
- Risks/study notes: schema/code drift is the main risk; several types encode ABI-like constraints such as `name_type` max length 255 and kernel/userspace probe subtype choices, so changes must stay synchronized with MI constant strings and serializer behavior.
