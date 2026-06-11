# Research: sources/mold/test/defsym-lto.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/defsym-lto.sh`
Purpose: checks `-defsym` works across LTO, even when aliasing a live symbol to an otherwise dead function. Important symbols/config: LTO object defines `dead_func`, references undefined `live_func`, link maps `live_func=dead_func`. Dependencies/integration: gated by `test_cflags -flto`; exercises linker/plugin symbol rewriting before LTO dead-code decisions. Risks/study notes: this specifically guards against LTO dropping the aliased implementation.
