# Research: sources/llvm-project/llvm/test/MC/AArch64/SME/sumops-32.s

Source group: `group-006714-ccffffa77c82`
Grouped report: `Docs/researches/groups/group-006714-ccffffa77c82_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME/sumops-32.s`
Positive encoding/disassembly coverage for `sumops` into `za?.s`. It is structurally parallel to `sumopa-32.s` but with different opcode bytes, so it distinguishes the “sumops” opcode from “sumopa” while keeping the same operand grammar and SME feature requirement. Useful study comparison: only the opcode field changes, not the operand contract.
