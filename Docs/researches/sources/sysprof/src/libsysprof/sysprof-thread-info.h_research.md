# Research: sources/sysprof/src/libsysprof/sysprof-thread-info.h

Source group: `group-007637-5e495b8cb239`
Grouped report: `Docs/researches/groups/group-007637-5e495b8cb239_research.md`

## `sources/sysprof/src/libsysprof/sysprof-thread-info.h`
- Public opaque API for thread metadata with getters for process, thread id, and main-thread predicate.
- Depends on `sysprof-document-process.h`, tying thread info to parsed capture processes.
- Study note: there is no public constructor, so instances are document-derived objects only.
