# Research: sources/systemtap/runtime/linux/map_list.h

Source group: `group-007656-e7595c318bd7`
Grouped report: `Docs/researches/groups/group-007656-e7595c318bd7_research.md`

## `sources/systemtap/runtime/linux/map_list.h`
Purpose: abstracts Linux list/hlist APIs behind map-runtime-friendly names. Key symbols/deps: aliases like `mlist_head`, `INIT_MLIST_HEAD`, `mhlist_add_head`, `mhlist_for_each_entry`, plus tiny `list_next()` / `list_prev()` helpers. Integration/risk/study: thin wrapper layer used by map code to reduce platform-specific branching.
