# Research: sources/mold/test/large-text.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/large-text.sh`
Purpose: checks very large `.text` sections do not break linking/execution. Important symbols/config: assembler `foo` with `.space 20*1024*1024`; separate C `main` prints hello. Dependencies/integration: large-address/layout robustness. Risks/study notes: good stress test for offset/relocation calculations.
