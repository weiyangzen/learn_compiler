# Research: sources/llvm-project/llvm/test/ExecutionEngine/JITLink/RISCV/ELF_relax_call.s

Source group: `group-006709-0d2cc331ab28`
Grouped report: `Docs/researches/groups/group-006709-0d2cc331ab28_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/RISCV/ELF_relax_call.s`
Purpose: large relaxation regression for non-RVC RISC-V calls and jumps. Important symbols `main`..`p` are deliberately spaced around relaxation boundaries so some `call/jump` sites relax to `jal` while others stay as AUIPC/JALR pairs; integration checks both pre-fixup graph edges and final instruction encodings. Risk/study note: this is a layout-sensitive test that documents iterative relaxation behavior well.
