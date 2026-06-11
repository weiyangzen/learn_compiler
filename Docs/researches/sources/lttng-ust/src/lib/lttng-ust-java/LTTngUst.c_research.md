# Research: sources/lttng-ust/src/lib/lttng-ust-java/LTTngUst.c

Source group: `group-007373-665cd8ef9c65`
Grouped report: `Docs/researches/groups/group-007373-665cd8ef9c65_research.md`

## `sources/lttng-ust/src/lib/lttng-ust-java/LTTngUst.c`
Native implementation of the simple `org.lttng.ust.LTTngUst` API: it converts Java strings and emits one of five fixed tracepoint variants. Integration is straightforward JNI-to-tracepoint dispatch through provider `lttng_ust_java`; risk/study note: user-supplied event “name” is payload data, not the actual CTF event name.
