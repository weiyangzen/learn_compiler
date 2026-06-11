# Research: sources/mold/test/entry.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/entry.sh`
Purpose: checks `-e` sets ELF entry point to arbitrary absolute symbols. Important symbols/config: assembler equates `foo=0x1000`, `bar=0x2000`; `readelf -e` must reflect selected address. Dependencies/integration: skipped on PPC64 due to `.opd` indirection. Risks/study notes: demonstrates entry can target ABS symbols, not only code labels.
