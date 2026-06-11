# Research: sources/llvm-project/llvm/test/CodeGen/BPF/assembler-disassembler-v4.s

Source group: `group-006705-82aea94b77ae`
Grouped report: `Docs/researches/groups/group-006705-82aea94b77ae_research.md`

## `sources/llvm-project/llvm/test/CodeGen/BPF/assembler-disassembler-v4.s`
- Purpose: checks assembler/disassembler support for BPF v4 instructions and syntax additions.
- Key symbols/config: `llvm-mc -triple bpfel --mcpu=v4`, `llvm-objdump -d --mattr=+alu32`, and checks for `bswap`, sign-extending loads/casts, signed div/mod, and acquire/release ops.
- Dependencies/integration: tests instruction encoding/printing across assembler and disassembler.
- Risks/study notes: tightly coupled to textual disassembly syntax, not just binary encoding.
