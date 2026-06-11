# Research: sources/llvm-project/llvm/test/tools/llvm-dwp/Inputs/overflow/debug_info_v5.s

Source group: `group-007001-f288afa34306`
Grouped report: `Docs/researches/groups/group-007001-f288afa34306_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-dwp/Inputs/overflow/debug_info_v5.s`
Purpose: DWARF v5 version of the overflowed split-DWARF input. Important bits: `DW_TAG_skeleton_unit`, `DW_UT_split_compile`, v5 `str_offsets` and `addr_base` forms, and huge padded `.debug_info.dwo`. Dependencies/integration: exercises v5 dwp handling of skeleton/DWO unit pairs under extreme section sizes. Risks/study notes: useful for comparing v4 GNU extensions vs v5 standard forms.
