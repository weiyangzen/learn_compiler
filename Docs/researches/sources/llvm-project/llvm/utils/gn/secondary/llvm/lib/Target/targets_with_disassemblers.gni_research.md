# Research: sources/llvm-project/llvm/utils/gn/secondary/llvm/lib/Target/targets_with_disassemblers.gni

Source group: `group-007289-f24d42f5d2b8`
Grouped report: `Docs/researches/groups/group-007289-f24d42f5d2b8_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/llvm/lib/Target/targets_with_disassemblers.gni`
Purpose: computes which selected targets have disassemblers. Key symbol: `targets_with_disassemblers`, excluding `NVPTX`. Integration: used by aggregate target groups and tools. Risks/study: simple but tool behavior depends on this list being accurate.
