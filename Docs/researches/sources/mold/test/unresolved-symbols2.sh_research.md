# Research: sources/mold/test/unresolved-symbols2.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/unresolved-symbols2.sh`
Purpose: checks unresolved-symbol policy in a shared object under `-z defs`. Important symbols/config: PIC object defines `bar()` calling undefined `foo`; link with `--unresolved-symbols,ignore-in-object-files` should succeed and dynsym must contain `UND foo`. Dependencies/integration: DSO unresolved handling override. Risks/study notes: shows `-z defs` can be relaxed selectively.
