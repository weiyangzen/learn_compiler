# Research: sources/mold/test/weak-undef4.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/weak-undef4.sh`
Purpose: tests archive extraction behavior with weak refs: a strong reference elsewhere should pull archive members, but a lone weak ref should not. Important symbols/config: `exe1` includes `a.o` calling `bar()` plus weak `foo`, archive provides `foo` and `bar`; `exe2` has only weak `foo`; outputs are `2` and `-1`. Dependencies/integration: weak refs do not root archive extraction. Risks/study notes: very instructive archive-resolution case.
