# Research: sources/mold/test/emit-relocs.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/emit-relocs.sh`
Purpose: basic `-emit-relocs` smoke test for C code. Important symbols/config: executable prints “Hello world” and must retain `rela?.text`. Dependencies/integration: verifies reloc section emission in final executable. Risks/study notes: foundation for tooling that consumes post-link relocations.
