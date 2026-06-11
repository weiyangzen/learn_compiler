# Research: sources/mold/test/discard.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/discard.sh`
Purpose: exercises symbol stripping levels `--discard-locals`, `--discard-all`, and `--strip-all`. Important symbols/config: assembler file defines `_start`, global `foo`, local `.Lbar`; multiple links inspect symbol-table retention. Dependencies/integration: direct `./mold` invocation, architecture skips for targets with incompatible local-label behavior. Risks/study notes: distinguishes local-label stripping from broader global/symtab stripping.
