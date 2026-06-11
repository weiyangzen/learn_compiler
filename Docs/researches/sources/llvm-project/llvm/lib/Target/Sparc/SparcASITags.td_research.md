# Research: sources/llvm-project/llvm/lib/Target/Sparc/SparcASITags.td

Source group: `group-006586-a156cefe5a27`
Grouped report: `Docs/researches/groups/group-006586-a156cefe5a27_research.md`

## `sources/llvm-project/llvm/lib/Target/Sparc/SparcASITags.td`
- Purpose: TableGen source for symbolic SPARCv9 ASI tags and lookup tables.
- Important symbols: `ASITag` class, `ASITagsList`, `lookupASITagByName`, `lookupASITagByAltName`, and concrete `ASI_*` definitions.
- Dependencies/integration: generates searchable tables consumed by the asm parser and instruction printer.
- Risks/study notes: only one alternate name is supported per tag, and the visible set here is a subset of all possible ASIs, limited to what this backend models.
