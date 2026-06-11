# Research: sources/lttng-modules/src/lttng-ring-buffer-metadata-client.c

Source group: `group-007308-be8d16c6f383`
Grouped report: `Docs/researches/groups/group-007308-be8d16c6f383_research.md`

## `sources/lttng-modules/src/lttng-ring-buffer-metadata-client.c`
Purpose: template instantiation for the metadata channel transport with splice output.

Important symbols/configuration: discard mode, name `"metadata"`, output `RING_BUFFER_SPLICE`.

Dependencies: shared metadata client template.

Integration role: provides one concrete transport used for session metadata channels.

Risks: logic lives in the template.

Study notes: pair with the metadata client header.
