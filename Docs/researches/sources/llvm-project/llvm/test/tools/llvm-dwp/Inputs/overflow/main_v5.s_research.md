# Research: sources/llvm-project/llvm/test/tools/llvm-dwp/Inputs/overflow/main_v5.s

Source group: `group-007001-f288afa34306`
Grouped report: `Docs/researches/groups/group-007001-f288afa34306_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-dwp/Inputs/overflow/main_v5.s`
Purpose: v5 companion object for overflow tests. Important bits: `DW_TAG_skeleton_unit`, `.debug_str_offsets` tables, split compile unit plus base type DIE in `.debug_info.dwo`. Dependencies/integration: same role as `main_v4.s`, but through v5 section/index conventions. Risks/study notes: watch the difference between skeleton `.debug_info` and payload `.debug_info.dwo`.
