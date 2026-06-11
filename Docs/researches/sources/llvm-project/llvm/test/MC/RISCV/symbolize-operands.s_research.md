# Research: sources/llvm-project/llvm/test/MC/RISCV/symbolize-operands.s

Source group: `group-006941-7c6273a5c037`
Grouped report: `Docs/researches/groups/group-006941-7c6273a5c037_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/symbolize-operands.s`
Purpose: verifies objdump `--symbolize-operands` output for branches, jumps, calls, and local labels. Important symbols/config: `.LBB*` labels, `blez`, `j`, `beqz/bnez`, `jal`, `call`, and numeric branch targets that should render as `<L*>` or `<.text+...>`. Dependencies/integration: couples assembler label layout with disassembler symbolization formatting; risk/study note: formatting-sensitive test.
