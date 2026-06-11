# Research: sources/sysprof/src/libsysprof/sysprof-document-bitset-index.c

Source group: `group-007634-b7217a683049`
Grouped report: `Docs/researches/groups/group-007634-b7217a683049_research.md`

## `sources/sysprof/src/libsysprof/sysprof-document-bitset-index.c`
Implements the filtered list-model proxy by translating exposed positions through `egg_bitset_get_nth()`. It is a lightweight indexing layer, but it does not forward source-model or bitset mutation signals, so consumers likely need a fresh wrapper when membership changes.
