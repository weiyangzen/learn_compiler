# Research: sources/pkg-config/glib/glib/gbookmarkfile.h

Source group: `group-007611-f4169debe4d7`
Grouped report: `Docs/researches/groups/group-007611-f4169debe4d7_research.md`

## `sources/pkg-config/glib/glib/gbookmarkfile.h`
- Declares the opaque `GBookmarkFile` API and its error domain/enum for bookmark parsing and manipulation.
- Important symbols: `G_BOOKMARK_FILE_ERROR`, `GBookmarkFileError`, lifecycle/load/store functions, per-bookmark metadata accessors, application/group management, and movement/removal helpers.
- Dependencies/config: public header depends on `gerror.h` and `time.h`; all functions are availability-annotated for ABI stability.
- Integration role: the stable consumer-facing contract for bookmark document handling; implementation details remain opaque.
- Risks/study notes: this header documents several behavioral contracts that are worth cross-checking against implementation, especially nullable `groups`, error conditions for missing values, and application registration semantics.
