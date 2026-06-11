# Research: sources/lttng-modules/src/lttng-ring-buffer-client-overwrite.c

Source group: `group-007308-be8d16c6f383`
Grouped report: `Docs/researches/groups/group-007308-be8d16c6f383_research.md`

## `sources/lttng-modules/src/lttng-ring-buffer-client-overwrite.c`
Purpose: template instantiation for overwrite-mode relay transport with splice output.

Important symbols/configuration: mode `RING_BUFFER_OVERWRITE`, name `"overwrite"`, output `RING_BUFFER_SPLICE`.

Dependencies: shared template.

Integration role: concrete overwrite transport registration used by channel creation when requested by name.

Risks: same as other wrappers.

Study notes: together, the four wrapper files define the user-visible transport matrix.
