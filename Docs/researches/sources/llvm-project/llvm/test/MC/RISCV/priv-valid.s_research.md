# Research: sources/llvm-project/llvm/test/MC/RISCV/priv-valid.s

Source group: `group-006936-336761a217bf`
Grouped report: `Docs/researches/groups/group-006936-336761a217bf_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/priv-valid.s`
Positive privileged-instruction encoding and disassembly coverage under `+svinval`. It includes `sret`, `mret`, `wfi`, `sfence.vma`, `sinval.vma`, `sfence.w.inval`, and `sfence.inval.ir`; this is the minimal reference set for common privileged system instructions in LLVM MC.
