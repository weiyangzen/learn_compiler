# Research: sources/lttng-modules/src/lttng-ring-buffer-metadata-mmap-client.c

Source group: `group-007308-be8d16c6f383`
Grouped report: `Docs/researches/groups/group-007308-be8d16c6f383_research.md`

## `sources/lttng-modules/src/lttng-ring-buffer-metadata-mmap-client.c`
Purpose: template instantiation for the metadata channel transport with mmap output.

Important symbols/configuration: name `"metadata-mmap"` and `RING_BUFFER_OUTPUT_TEMPLATE=RING_BUFFER_MMAP`.

Dependencies: shared metadata client template.

Integration role: mmap-capable metadata transport variant.

Risks: no unique logic here.

Study notes: macro-only wrapper.
