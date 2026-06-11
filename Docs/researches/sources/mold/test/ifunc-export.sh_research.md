# Research: sources/mold/test/ifunc-export.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/ifunc-export.sh`
Purpose: checks a shared library exports a global IFUNC correctly in dynsym. Important symbols/config: `foobar` defined as IFUNC, `readelf --dyn-syms` must show global default IFUNC. Dependencies/integration: metadata-only counterpart to runtime IFUNC tests. Risks/study notes: no consumer link here; pure export-type regression.
