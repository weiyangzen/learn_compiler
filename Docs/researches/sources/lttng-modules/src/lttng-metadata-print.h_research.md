# Research: sources/lttng-modules/src/lttng-metadata-print.h

Source group: `group-007308-be8d16c6f383`
Grouped report: `Docs/researches/groups/group-007308-be8d16c6f383_research.md`

## `sources/lttng-modules/src/lttng-metadata-print.h`
Purpose: public declarations for metadata cache write helpers.

Important symbols/configuration: exposes `lttng_metadata_begin/end`, raw append helpers, and formatted printing entry points.

Dependencies: `va_list` wrapper plus LTTng session/internal event types.

Integration role: used by metadata formatting code (`lttng-kernel-mj-gen.c`, CTF metadata emitters, and session/event statedump paths).

Risks: none in the header itself; correctness depends on callers respecting begin/end discipline.

Study notes: this header is the narrow API boundary around metadata cache mutation.
