# Research: sources/lttng-modules/src/lttng-ring-buffer-client-mmap-overwrite.c

Source group: `group-007308-be8d16c6f383`
Grouped report: `Docs/researches/groups/group-007308-be8d16c6f383_research.md`

## `sources/lttng-modules/src/lttng-ring-buffer-client-mmap-overwrite.c`
Purpose: template instantiation for overwrite-mode relay transport with mmap output.

Important symbols/configuration: mode `RING_BUFFER_OVERWRITE`, name `"overwrite-mmap"`, output `RING_BUFFER_MMAP`.

Dependencies: shared template.

Integration role: concrete overwrite+mmap transport registration.

Risks: overwrite semantics affect data loss behavior, but that logic lives in the ring buffer library/template.

Study notes: this is another macro-only build variant.
