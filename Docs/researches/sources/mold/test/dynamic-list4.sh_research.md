# Research: sources/mold/test/dynamic-list4.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/dynamic-list4.sh`
Purpose: validates that dynamic-list-limited exports affect symbol interposition between DSOs. Important symbols/config: `b.so` exports only `foo`/`bar`, not `baz`; when `d.so` is loaded first, its `foo`/`bar` interpose but `baz1` remains from `b.so`. Dependencies/integration: runtime test of export surface, not just dynsym contents. Risks/study notes: demonstrates integration role of export policy in dynamic binding behavior.
