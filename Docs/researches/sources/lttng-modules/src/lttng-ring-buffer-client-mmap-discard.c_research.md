# Research: sources/lttng-modules/src/lttng-ring-buffer-client-mmap-discard.c

Source group: `group-007308-be8d16c6f383`
Grouped report: `Docs/researches/groups/group-007308-be8d16c6f383_research.md`

## `sources/lttng-modules/src/lttng-ring-buffer-client-mmap-discard.c`
Purpose: template instantiation for discard-mode relay transport with mmap output.

Important symbols/configuration: string name `"discard-mmap"` and `RING_BUFFER_OUTPUT_TEMPLATE=RING_BUFFER_MMAP`.

Dependencies: shared ring buffer client template.

Integration role: provides the mmap-capable discard transport variant.

Risks: same template caveats as above.

Study notes: compare only macro values against the other three transport wrappers.
