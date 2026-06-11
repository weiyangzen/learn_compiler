# Research: sources/perfetto/include/perfetto/ext/base/flags.h

Source group: `group-007461-f2770256ffd7`
Grouped report: `Docs/researches/groups/group-007461-f2770256ffd7_research.md`

## `sources/perfetto/include/perfetto/ext/base/flags.h`
- Provides feature-flag access macros. On Android in-tree builds it consumes generated `perfetto_flags.h`; elsewhere it defines fallback `PERFETTO_FLAGS_*` macros in terms of build flags and constants.
- Integration bridges Android `aconfig` style flags and non-Android builds. Risk is divergence between generated Android flags and fallback definitions if not kept in sync.
