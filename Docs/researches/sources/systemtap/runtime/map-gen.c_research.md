# Research: sources/systemtap/runtime/map-gen.c

Source group: `group-007657-7e512726aee1`
Grouped report: `Docs/researches/groups/group-007657-7e512726aee1_research.md`

## `sources/systemtap/runtime/map-gen.c`
- Macro template that generates concrete map implementations for combinations of key arity/types and value type (`STRING`, `INT64`, `STAT`).
- Major generated pieces: typed node struct, key extraction, MurmurHash3-based hashing, constructors, set/add/get/delete/exists operations, sorting wrappers, and optional pmap generation via `pmap-gen.c`.
- Config surface is entirely preprocessor-driven: `VALUE_TYPE`, `KEY1_TYPE..KEY9_TYPE`, `MAP_DO_PMAP`, `KEY_MAPENTRIES`, `KEY_STAT_WRAP`, `KEY_HIST_TYPE`, etc.
- Integration role: code generator within the C preprocessor; included repeatedly to instantiate runtime map APIs used by translated scripts.
- Risks/study notes: correctness depends on disciplined define/undef sequencing. Hashing mixes string and int64 keys consistently, seeded by global `stap_hash_seed`. String keys/values are fixed-size and truncated at `MAP_STRING_LENGTH`.
