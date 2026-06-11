# Research: sources/llvm-project/llvm/test/tools/llvm-objdump/BPF/disassemble-symbolize-operands.s

Source group: `group-007185-37eb4be67e7e`
Grouped report: `Docs/researches/groups/group-007185-37eb4be67e7e_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-objdump/BPF/disassemble-symbolize-operands.s`
- Purpose: Tests that BPF disassembly defaults to operand symbolization, and that `--no-symbolize-operands` suppresses synthetic labels. The tiny program uses forward/backward branches so objdump can label `main`, `L0`, and `L1`.
- Dependencies/integration/risk/study notes: Important behavior is option-defaulting rather than instruction semantics. This file cleanly separates label synthesis from raw immediate formatting.
