# Research: sources/mold/test/icf-safe.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/icf-safe.sh`
Purpose: tests `-icf=safe` refuses to merge address-taken identical functions but can merge when addresses are unused. Important symbols/config: identical `foo1/2/3`; first executable compares addresses and expects `0 0`, second just calls them and must run. Dependencies/integration: distinguishes safe semantic equivalence from byte identity. Risks/study notes: includes an s390x compiler quirk guard for relocation kinds.
