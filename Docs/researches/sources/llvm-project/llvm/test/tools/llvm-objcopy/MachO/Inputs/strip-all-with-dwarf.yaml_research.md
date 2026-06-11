# Research: sources/llvm-project/llvm/test/tools/llvm-objcopy/MachO/Inputs/strip-all-with-dwarf.yaml

Source group: `group-007185-37eb4be67e7e`
Grouped report: `Docs/researches/groups/group-007185-37eb4be67e7e_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-objcopy/MachO/Inputs/strip-all-with-dwarf.yaml`
- Purpose: Mach-O object fixture for strip behavior in the presence of DWARF and Apple accelerator sections. It packs `__debug_*`, `__apple_*`, relocations inside debug sections, plus regular text/data/unwind content.
- Dependencies/integration/risk/study notes: Important visible schemas are `DWARF.debug_str`, `debug_abbrev`, `debug_info`, `debug_line`, section relocation lists, and symbol/string tables. This is a high-value study file for understanding how strip operations should remove symbol/debug records without corrupting section layout or relocation-bearing debug sections.
