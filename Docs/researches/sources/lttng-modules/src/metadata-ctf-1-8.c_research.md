# Research: sources/lttng-modules/src/metadata-ctf-1-8.c

Source group: `group-007309-ade8bfdb22c1`
Grouped report: `Docs/researches/groups/group-007309-ade8bfdb22c1_research.md`

## `sources/lttng-modules/src/metadata-ctf-1-8.c`
Serializes session/channel/event metadata as CTF 1.8 text. It walks LTTng type descriptors and prints CTF declarations for fields, enums, variants, arrays, sequences, clocks, stream headers, and environment data.

Important symbols:
`_lttng_type_statedump()` / `_lttng_field_statedump()` are recursive serializers.
`lttng_event_recorder_metadata_statedump_ctf_1_8()` writes per-event definitions.
`lttng_channel_metadata_statedump_ctf_1_8()` writes stream-class-like info.
`lttng_session_metadata_statedump_ctf_1_8()` writes trace, env, clock, packet context, and event header aliases.

Dependencies and integration:
Depends on `lttng_metadata_printf()` and the in-memory LTTng type system. Uses kernel `utsname`, current UTS namespace hostname, DMI product UUID, and trace clock accessors.

Risks/study notes:
CTF 1.8 limitations are encoded explicitly: variants cannot express nonzero alignment nestably, and nested arrays/sequences are limited. Field ordering matters because sequences/variants can refer to the previous field name when explicit length/tag names are absent. String escaping is handled manually for metadata safety.
