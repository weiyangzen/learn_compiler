# Research: sources/llvm-project/llvm/test/DebugInfo/X86/dwp-v5-tu.s

Source group: `group-006708-dc9fdb0b0d87`
Grouped report: `Docs/researches/groups/group-006708-dc9fdb0b0d87_research.md`

## `sources/llvm-project/llvm/test/DebugInfo/X86/dwp-v5-tu.s`
Purpose: verifies that DWARFv5 split type units can be found in package files using `.debug_tu_index`, and that the abbreviation base from the index is added correctly. `.debug_abbrev.dwo` is padded so the real abbrev table begins 16 bytes into the section; `.debug_info.dwo` contains a split type unit with a child structure type `foo`. Dependencies are TU index routing plus split type-unit header parsing. Risk: abbreviation-base mishandling would typically surface as nonsense DIE tags.
