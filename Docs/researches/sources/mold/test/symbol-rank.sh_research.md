# Research: sources/mold/test/symbol-rank.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/symbol-rank.sh`
Purpose: tests symbol precedence between strong, weak, common, and archive-provided definitions. Important symbols/config: objects/archives define `a`, `b`, `c`, weak/undef/common variants; runtime expects `0 0 0 5`, proving local weak/strong/common ranking outcomes. Dependencies/integration: core symbol-resolution algorithm regression. Risks/study notes: dense but valuable study case.
