# Research: sources/mold/test/hash-style.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/hash-style.sh`
Purpose: checks default and override behavior for hash sections under direct mold invocation. Important symbols/config: default shared object should contain both `.hash` and `.gnu.hash`; `--hash-style=both --hash-style=none` should remove both. Dependencies/integration: option precedence/layout test. Risks/study notes: comment notes MIPS incompatibility with `.gnu.hash`, but file itself doesn’t skip.
