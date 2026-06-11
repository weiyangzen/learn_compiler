# Research: sources/llvm-project/llvm/test/DebugInfo/dwarfdump-dwp-str-offsets-64.yaml

Source group: `group-006709-0d2cc331ab28`
Grouped report: `Docs/researches/groups/group-006709-0d2cc331ab28_research.md`

## `sources/llvm-project/llvm/test/DebugInfo/dwarfdump-dwp-str-offsets-64.yaml`
Purpose: synthetic `.dwp` fixture proving `llvm-dwarfdump` can read a DWARF32 split CU whose `.debug_str_offsets.dwo` contribution is DWARF64. Important symbols/config are the explicit ELF sections, the DWO abbrev/info payloads, and the 64-bit offset table contents; integration is via `yaml2obj` plus `--debug-str-offsets --debug-info`. Risk: highly format-sensitive, but it documents mixed-format split-DWARF expectations well.
