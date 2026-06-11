# Research: sources/llvm-project/llvm/test/MC/RISCV/rv64xtheadfmemidx-valid.s

Source group: `group-006938-f2221a87f28e`
Grouped report: `Docs/researches/groups/group-006938-f2221a87f28e_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rv64xtheadfmemidx-valid.s`
Positive encoding matrix for indexed floating loads/stores `th.flr*`/`th.fsr*` and their unsigned variants under `+d,+xtheadfmemidx`. The important configuration is the small mode immediate `[0,3]`; integration-wise this anchors assembler/disassembler support for T-Head FP indexed memory on RV64.
