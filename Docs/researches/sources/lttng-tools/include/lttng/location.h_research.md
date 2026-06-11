# Research: sources/lttng-tools/include/lttng/location.h

Source group: `group-007312-6699c63e4480`
Grouped report: `Docs/researches/groups/group-007312-6699c63e4480_research.md`

## `sources/lttng-tools/include/lttng/location.h`
Public opaque API for trace archive locations returned by rotation/destruction flows. It exposes type/status/protocol enums and typed getters for local absolute paths or relay host/ports/protocol/relative path. Integration role is stable read-only inspection of archived trace destinations without exposing internal ownership or serialization details. Main risk is caller confusion around ownership: returned strings remain owned by the location object.
