# Research: sources/perfetto/include/perfetto/ext/base/thread_annotations.h

Source group: `group-007462-9cd85271ead4`
Grouped report: `Docs/researches/groups/group-007462-9cd85271ead4_research.md`

## `sources/perfetto/include/perfetto/ext/base/thread_annotations.h`
Purpose: exposes TSAN benign-race annotation macro when supported. Important symbols: `PERFETTO_ANNOTATE_BENIGN_RACE_SIZED`. Integration role: lets low-level concurrent structures document intentional races in sanitizer builds. Study note: Windows TSAN is explicitly excluded, so annotations disappear there.
