# Research: sources/mold/test/ifunc-static-pie.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/ifunc-static-pie.sh`
Purpose: checks IFUNC support in `-static-pie`. Important symbols/config: IFUNC `foo` resolves to `hello`, executable linked static PIE and run. Dependencies/integration: tough combination of static relocation processing and PIE semantics. Risks/study notes: guarded by both `-static-pie` and IFUNC support probes.
