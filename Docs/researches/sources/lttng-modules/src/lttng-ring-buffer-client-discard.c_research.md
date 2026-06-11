# Research: sources/lttng-modules/src/lttng-ring-buffer-client-discard.c

Source group: `group-007308-be8d16c6f383`
Grouped report: `Docs/researches/groups/group-007308-be8d16c6f383_research.md`

## `sources/lttng-modules/src/lttng-ring-buffer-client-discard.c`
Purpose: template instantiation for the standard relay ring buffer transport in discard mode with splice output.

Important symbols/configuration: sets `RING_BUFFER_MODE_TEMPLATE=RING_BUFFER_DISCARD`, string name `"discard"`, and output mode `RING_BUFFER_SPLICE`, then includes `lttng-ring-buffer-client.h`.

Dependencies: entirely driven by the shared template header.

Integration role: registers one concrete transport name, typically `"relay-discard"`.

Risks: behavior is defined in the template; this file only selects build-time mode/output.

Study notes: useful mainly as a transport variant marker, not for unique logic.
