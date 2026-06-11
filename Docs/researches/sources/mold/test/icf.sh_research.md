# Research: sources/mold/test/icf.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/icf.sh`
Purpose: tests aggressive `-icf=all` merges truly identical functions even when pointer equality is observed, but not different bodies. Important symbols/config: `foo1` and `foo2` identical, `foo3` semantically different; runtime expects `1 0`. Dependencies/integration: functional runtime check of all-ICF behavior. Risks/study notes: skipped on PPC64 where function pointers target descriptors.
