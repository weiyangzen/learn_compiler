# Research: sources/mold/test/hidden-weak-undef.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/hidden-weak-undef.sh`
Purpose: ensures hidden weak undefined symbols are not exported in a DSO dynsym. Important symbols/config: `foo` is weak+hidden undefined, `bar` calls it; dynsym should contain only `bar`. Dependencies/integration: tests import/export filtering for weak hidden refs. Risks/study notes: hidden undefineds can still exist internally without becoming ABI.
