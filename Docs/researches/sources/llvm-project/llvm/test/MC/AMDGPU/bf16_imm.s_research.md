# Research: sources/llvm-project/llvm/test/MC/AMDGPU/bf16_imm.s

Source group: `group-006754-1bb56b82b8cf`
Grouped report: `Docs/researches/groups/group-006754-1bb56b82b8cf_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/bf16_imm.s`
Purpose: same BF16 immediate coverage as above, but under `+real-true16` with low-half register notation (`v2.l`).
Important symbols/configuration: uses `.l` subregister syntax on BF16 destination/accumulator operands.
Dependencies/integration: tests interaction between true16 register parsing and BF16 literal encoding/printing.
Risks/study notes: compare against the fake16 file to see what changes are syntax-level (`.l`) versus constant-handling behavior (mostly unchanged).
