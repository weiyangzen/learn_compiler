# Research: sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/typeunit-name.s

Source group: `group-007000-4a1756fcae66`
Grouped report: `Docs/researches/groups/group-007000-4a1756fcae66_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/typeunit-name.s`
Purpose: proves `-name=` filtering searches type units too, both normal v4 `.debug_types` and split v5 `.debug_types.dwo`. Key symbols are duplicated names in the unit DIE and structure DIE (`V4_type_unit`, `V5_split_type_unit`) plus paired abbrev sections; integration is with name matching across unit kinds, and the study note is that the test intentionally uses identical unit/type names so each filter must hit twice.
