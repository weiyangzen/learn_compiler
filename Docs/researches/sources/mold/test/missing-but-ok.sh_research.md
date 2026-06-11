# Research: sources/mold/test/missing-but-ok.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/missing-but-ok.sh`
Purpose: ensures unused undefined globals in object files do not block direct mold link when never referenced. Important symbols/config: assembler exports `_start` and declares global `foo` label name only; link succeeds. Dependencies/integration: negative-space test around undefined diagnostics. Risks/study notes: simple but clarifies that mere global names aren’t unresolved references.
