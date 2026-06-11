# Research: sources/mold/test/emit-relocs-cpp.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/emit-relocs-cpp.sh`
Purpose: checks `-emit-relocs` preserves relocation sections in a C++ executable. Important symbols/config: executable should run and contain `rela?.text` and `rela?.eh_frame`. Dependencies/integration: architecture skip for ARM; validates relocation-section emission beyond plain text. Risks/study notes: `.eh_frame` relocation retention is important for debugging/unwinding tools.
