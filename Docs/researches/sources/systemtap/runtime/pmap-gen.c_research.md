# Research: sources/systemtap/runtime/pmap-gen.c

Source group: `group-007658-4766e00d9a56`
Grouped report: `Docs/researches/groups/group-007658-4766e00d9a56_research.md`

## `sources/systemtap/runtime/pmap-gen.c`
Template included via `map-gen.c` to emit typed per-CPU map (`PMAP`) helpers for different key arities and value/stat types. Key symbols are `KEYSYM(...)`-generated functions for compare/copy/update/new/set/add/get/agg/del, driven by macros like `KEY_ARITY`, `KEYn_TYPE`, `VALUE_TYPE`, `MAP_COPY_VAL`, `MAP_GET_CPU`, `ALLKEYS(D)`, and histogram/stat flags (`KEY_MAPENTRIES`, `KEY_HIST_TYPE`, `STAT_OP_*`). It depends on the surrounding map runtime to provide node layouts, hash/equality macros, per-CPU map access, and aggregation helpers; integration role is “typed façade over generic map machinery.” Risks: macro-heavy expansion is brittle, `_stp_pmap_get()` mutates/clears aggregate state while scanning CPUs, and the variadic constructor silently warns on unknown tags instead of failing hard.
