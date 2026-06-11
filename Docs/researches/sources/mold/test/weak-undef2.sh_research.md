# Research: sources/mold/test/weak-undef2.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/weak-undef2.sh`
Purpose: checks a weak undefined reference in one object does not suppress a strong undefined error in another. Important symbols/config: `a.o` weakly references `foo`, `b.o` strongly references it via `bar()`; final link must still fail on undefined `foo`. Dependencies/integration: symbol resolution should consider strongest need. Risks/study notes: easy bug source if weak refs are mishandled globally.
