# Research: sources/sysprof/src/libsysprof/sysprof-address-layout.c

Source group: `group-007633-5c91ac14cdfc`
Grouped report: `Docs/researches/groups/group-007633-5c91ac14cdfc_research.md`

## `sources/sysprof/src/libsysprof/sysprof-address-layout.c`
- Purpose: implements an address-to-mmap lookup structure with lazy sorting and overlap deduplication, also exposing `GListModel` access to the mmap list.
- Important symbols/config: `compare_mmaps()`, `find_duplicates()`, and `find_by_address()` drive sort/dedupe/bsearch; `mmaps_dirty` delays work until first lookup.
- Dependencies/integration: uses `gtk_tim_sort`, `EggBitset`, and `SysprofDocumentMmap` getters; `g_list_model_items_changed()` notifies consumers after compaction.
- Risks/study notes: overlap handling intentionally drops earlier overlapping entries, favoring later/larger mappings; that improves deterministic lookup but can hide legitimate overlapping views.
