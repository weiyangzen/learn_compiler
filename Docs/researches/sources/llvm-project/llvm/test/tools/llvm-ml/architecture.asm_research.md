# Research: sources/llvm-project/llvm/test/tools/llvm-ml/architecture.asm

Source group: `group-007184-94f788b37b34`
Grouped report: `Docs/researches/groups/group-007184-94f788b37b34_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-ml/architecture.asm`
Purpose: verifies 64-bit register parsing in 64-bit modes (`llvm-ml64` and `llvm-ml -m64`). Important symbols/configuration: single `xor rax, rax` acceptance test. Dependencies/integration: checks mode selection plumbing rather than codegen complexity. Risks/study notes: minimal smoke test for architectural mode gating.
