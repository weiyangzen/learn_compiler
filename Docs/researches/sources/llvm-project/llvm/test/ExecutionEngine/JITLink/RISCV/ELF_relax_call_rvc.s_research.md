# Research: sources/llvm-project/llvm/test/ExecutionEngine/JITLink/RISCV/ELF_relax_call_rvc.s

Source group: `group-006709-0d2cc331ab28`
Grouped report: `Docs/researches/groups/group-006709-0d2cc331ab28_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/RISCV/ELF_relax_call_rvc.s`
Purpose: RVC-enabled counterpart to `ELF_relax_call.s`, including RV32-only `c.jal` behavior. It checks graph edges, final code sizes, and final encodings for symbols `main`..`p`, distinguishing RV32 and RV64 outcomes. Study note: this is one of the clearest executable specs for JITLink’s RVC relaxation rules.
