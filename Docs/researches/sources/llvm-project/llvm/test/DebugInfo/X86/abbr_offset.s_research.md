# Research: sources/llvm-project/llvm/test/DebugInfo/X86/abbr_offset.s

Source group: `group-006707-449b44b17afc`
Grouped report: `Docs/researches/groups/group-006707-449b44b17afc_research.md`

## `sources/llvm-project/llvm/test/DebugInfo/X86/abbr_offset.s`
- Purpose: regression for nonzero abbreviation-section offsets, simulating `ld -r` output.
- Important symbols/config: two separate abbrev tables `.Labbrev1` and `.Labbrev2`; two compilation units in `.debug_info` point at different abbrev offsets; `FileCheck` expects `abbr_offset = 0x0000` and `0x0008`.
- Dependencies/integration: tests DWARF reader’s ability to honor per-CU abbrev offsets.
- Risks/study notes: compact but ABI-relevant; failures here would imply parsers incorrectly assuming `.debug_abbrev` always starts at offset zero.
