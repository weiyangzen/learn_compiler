# Research: sources/llvm-project/llvm/utils/gn/secondary/llvm/lib/Target/targets_with_asm_parsers.gni

Source group: `group-007289-f24d42f5d2b8`
Grouped report: `Docs/researches/groups/group-007289-f24d42f5d2b8_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/llvm/lib/Target/targets_with_asm_parsers.gni`
Purpose: computes which selected targets have asm parsers. Key symbol: `targets_with_asm_parsers`, excluding `ARC`, `NVPTX`, and `XCore`. Integration: feeds forwarding groups like `AllTargetsAsmParsers`. Risks/study: exclusion list mentions targets not otherwise present in this GN subset, so portability with fuller upstream target sets depends on keeping these helpers in sync.
