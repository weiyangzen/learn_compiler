# Research: sources/mold/test/symbol-version3.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/symbol-version3.sh`
Purpose: checks a plain symbol gets default version assignment from script while extra `.symver` aliases coexist. Important symbols/config: `foo`, `foo@TEST2`, `foo@TEST3`; version script defines `TEST1 { global: foo; }`. Dependencies/integration: version-node precedence/defaulting. Risks/study notes: final plain unversioned `foo` must disappear in dynsym.
