# Research: sources/llvm-project/llvm/test/MC/AMDGPU/branch-comment.s

Source group: `group-006754-1bb56b82b8cf`
Grouped report: `Docs/researches/groups/group-006754-1bb56b82b8cf_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/branch-comment.s`
Purpose: checks how `llvm-objdump` annotates AMDGPU branch targets when symbols are stripped or preserved.
Important symbols/configuration: symbol `keep_symbol`, anonymous loops with/without surviving labels, direct numeric branch immediates.
Dependencies/integration: disassembler symbolization and branch comment formatting after `llvm-objcopy -S -K keep_symbol`.
Risks/study notes: comments note current branch-immediate limitations; this test captures current display behavior, not ideal assembler semantics.
